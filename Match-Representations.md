## Match Representations
Generally, we think of a match as a set of packets --- which map to a forwarding decision or are the input to the next table. We use different representations, as some are better suited for different operations. There are three different match representations that ofequivalence uses internally.

1. The Match() object: a dictionary type which maps the header field name to the value and mask.
	Matches are the easy-to-use API wich a 1:1 mapping to an OpenFlow match.
2. A [Header Space](https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final8.pdf) wildcard: which concatenates the value and mask of all header fields into a flat bit-vector
	Header Space wildcards make the intersection between two sets of packets fast to compute.
3. A [Binary Decision Diagram](https://en.wikipedia.org/wiki/Binary_decision_diagram) (BDD): a directed acyclic graph where every node represents the decision made if a bit in a packet's is 1 or 0.
	BDD's can store the combination of many OpenFlow-style value/mask matches in an efficient structure and are generally fast for all set operations.

### Match()

The easiest match format to use is the Match() object, as these have a 1:1 mapping to the TCAM value/mask matches as used by OpenFlow. Match.append(header-field name, value, mask) adds fields to the match, note that value and mask must be integers (not strings) and the mask can be None to represent an exact match. For example: 
```
from ofequivalence.rule import Match
m = Match()
m.append("IPV4_SRC", 0xc0a80001, None)
m.append("IPV4_DST", 0xc0a80000, 0xffffff00)
print(m)
... {IPV4_DST: 192.168.0.0/255.255.255.0, IPV4_SRC: 192.168.0.1}
del m["IPV4_SRC"]
print(m)
... {IPV4_SRC: 192.168.0.1}
m2 = Match()
m2.append("IPV4_DST", 0xc0a800a0, None)
m.append("TCP_SRC", 80, None)
print(m2.intersection(m))
... {TCP_SRC: 80, IPV4_DST: 192.168.0.160}
```
The definitions for header-fields come from [openflow_desc.py](../blob/master/ofequivalence/openflow_desc.py). To define a new header-field add it to the oxm_fields list. It is important to define a unique id and the correct field length in bits, as these are used during conversion to Header Space wildcards and BDD's.

### Header Space wildcard

[Header Space](https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final8.pdf) wildcards are bit-vectors stored in an integer type. Wildcards make the Match().intersection() operation above very fast to compute. The code for Header Space wildcards lives in [headerspace.py](../blob/master/ofequivalence/headerspace.py).

For conversion to a wildcard use Match.get_wildcard().
```
from ofequivalence.rule import Match
m = Match()
m.append("IPV4_SRC", 0xc0a80001, None)
m.append("IPV4_DST", 0xc0a80000, 0xffffff00)
wc = m.get_wildcard()
print(hex(wc))
... 0xffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffa555999555555556a55599955555ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff
```
For conversion from a wildcard back to a match use ofequivalence.headerspace.flow_wildcard_to_flowmatches. The first argument is the wildcard and second the Match() type to create.
```
from ofequivalence.headerspace import flow_wildcard_to_flowmatches
print(flow_wildcard_to_flowmatches(wc, Match))
>>> {IPV4_DST: 192.168.0.0/255.255.255.0, IPV4_SRC: 192.168.0.1}
```

### Binary Decision Diagrams (BDD)

BDD's are directed acyclic graphs which are an efficient form to represent a set of packets, and are ideally suited to perform set operations on. We use a multi-terminal BDD (MTBDD), where instead of representing a set of packets (mapped to true), sets of packets are mapped to forwarding decisions. BDD's structure is canonical and easily compared to another. A MTBDD maps from match to forwarding decision, so look-ups in this direction are fast.

There are three implementations of BDD's:
1. [cuddbdd.py](../blob/master/ofequivalence/cuddbdd.py) the default and recommended implementation which uses the CUDD BDD library.
2. [bdd.py](../blob/master/ofequivalence/bdd.py) for debug purposes, a pure python implementation
3. [cbdd.py](../blob/master/ofequivalence/cbdd.py) for debug purposes, a C++ implementation


To convert a match to a BDD use ofequivalence.cuddbdd.wc_to_BDD. It takes a Header Space wildcard as its first argument, then the forwarding decision (in any representation), followed by a hashable version of the decision. Here we will simply use a string for both.
To convert to a BDD
```
from ofequivalence.cuddbdd import wc_to_BDD
from ofequivalence.rule import Match
m = Match()
m.append("IPV4_SRC", 0xc0a80001, None)
m.append("IPV4_DST", 0xc0a80000, 0xffffff00)
bdd = wc_to_BDD(m.get_wildcard(), "output:1", "output:1")
print(bdd)
... <_cudd.BDD object at 0x7f5b8b9bf108>
print(len(bdd))
... 57
```
BDDs are not easily printable, though there size can be printed, which returns the number of nodes in the BDD. In this case it directly maps to the number of bits matched 32 (IPV4_SRC) + 24 (IPV4_DST)  + 1 (Forwarding decision node). To convert back to a Match()'s use the BDD_to_matches() iterator.
```
from ofequivalence.cuddbdd import BDD_to_matches
for match in BDD_to_matches(bdd):
	print(str(match[0]), ":", match[1])
... {IPV4_DST: 192.168.0.0/255.255.255.0, IPV4_SRC: 192.168.0.1} : output:1
```
A BDD can store multiple decisions, hence, BDD_to_matches() may return multiple Match()'s. BDD_to_matches() returns a tuple (match, left action, right action). In the example above right action is None, however a BDD resulting from BDD.difftagged() the right action is the differing action found in the other BDD.
Also note that, BDD's do not store a priority-order listed of match like OpenFlow uses, as such the matches returned by BDD_to_matches() are guaranteed to be non-overlapping. For example:
```
from ofequivalence.cuddbdd import wc_to_BDD, BDD_to_matches
from ofequivalence.rule import Match
m_prefix = Match()
m_prefix.append("IPV4_DST", 0xc0a80000, 0xffffff00)
m_exact = Match()
m_exact.append("IPV4_DST", 0xc0a800a0, None)
bdd_prefix = wc_to_BDD(m_prefix.get_wildcard(), "output:1", "output:1")
bdd_exact = wc_to_BDD(m_exact.get_wildcard(), "output:2", "output:2")
bdd_combined = bdd_exact + bdd_prefix # Adds the exact match decision at a high-priority than the prefix match
print(len(bdd_combined))
... 34
for match in BDD_to_matches(bdd_combined):
	print(str(match[0]), ":", match[1])
... {IPV4_DST: 192.168.0.0/255.255.255.128} : output:1
... {IPV4_DST: 192.168.0.128/255.255.255.224} : output:1
... {IPV4_DST: 192.168.0.160} : output:2
... {IPV4_DST: 192.168.0.161} : output:1
... {IPV4_DST: 192.168.0.162/255.255.255.254} : output:1
... {IPV4_DST: 192.168.0.164/255.255.255.252} : output:1
... {IPV4_DST: 192.168.0.168/255.255.255.248} : output:1
... {IPV4_DST: 192.168.0.176/255.255.255.240} : output:1
... {IPV4_DST: 192.168.0.192/255.255.255.192} : output:1
```



