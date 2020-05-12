
# BDD Ordering Notes

The node ordering of a BDD changes its size, here are some examples with give insight into
the size complexity of combining fields. Note the complexity of the BDD mainly comes from the
fact the it removes priority-order from rulesets, and this often results in a path for the inverse
of a match.

We note that the default ordering in ofequivalence's BDD places TCP_SRC at the root, followed by TCP_DST, UDP_SRC then UDP_DST last. Therefore the BDD encodes decisions based on the bits of the TCP_SRC header happen before TCP_DST.

Let's setup 8 random exact match BDDs for each of these for fields, and look at the resulting BDD size for different combinations.
```
import random
from random import randrange
try:
    from functools import reduce
except ImportError:
    pass
import operator
from ofequivalence.rule import Match
from ofequivalence.cuddbdd import wc_to_BDD, BDD_to_wcs, BDD_to_matches

random.seed(0)

tcp_src = []  # 8 random exact field matches with unique actions
tcp_dst = []  # All as BDDs
udp_dst = []
udp_src = []

action = 1  # A unique action counter
for _ in range(8):
    tcp_src.append(wc_to_BDD(
        Match([("TCP_SRC", randrange(1, 2**16), None)]).get_wildcard(),
        str(action), str(action)))
    action += 1
    tcp_dst.append(wc_to_BDD(
        Match([("TCP_DST", randrange(1, 2**16), None)]).get_wildcard(),
        str(action), str(action)))
    action += 1
    udp_src.append(wc_to_BDD(
        Match([("UDP_SRC", randrange(1, 2**16), None)]).get_wildcard(),
        str(action), str(action)))
    action += 1
    udp_dst.append(wc_to_BDD(
        Match([("UDP_DST", randrange(1, 2**16), None)]).get_wildcard(),
        str(action), str(action)))
    action += 1

def print_bdd_stats(bdd):
    print("Number of Nodes:", len(bdd))
    print("Number of Match()'s:", sum(1 for _ in BDD_to_wcs(bdd)))

tcp_src_bdd = reduce(operator.add, tcp_src)
tcp_dst_bdd = reduce(operator.add, tcp_dst)
udp_src_bdd = reduce(operator.add, udp_src)
udp_dst_bdd = reduce(operator.add, udp_dst)
```

```tcp_src[0]``` contains a BDD representing only one exact match and the associated forwarding decision.
```tcp_src_bdd``` contains a BDD with unique forwarding decisions for 8 random exact TCP source port matches combined.
```print_bdd_stats(bdd)``` prints the number of nodes in the BDD, and the number of match()'s it converts back to, this is also the number of unique paths through the BDD.

### A Single Match Rule
A single match rule always results in a node for every bit matched, plus one terminal node (i.e. the forwarding decision). In the case of a TCP or UDP port match; 16 bits of match + 1 terminating action = 17.
```
print_bdd_stats(tcp_src[0])
... Number of Nodes: 17
... Number of Match()'s: 1
```

### Combining Exact Matches on the Same Field 
Because exact matches on the same field are already mutually exclusive, priority between the rules is irrelevant and the size of the BDD grows by at most the sum of the nodes. For example:
```
print_bdd_stats(tcp_src_bdd)
Number of Nodes: 115
Number of Match()'s: 8
```
The total number of nodes is approximately 17*8=136, though the BDD has compressed away some nodes making this number smaller. The Match()'s returned are identical to those combined originally, all 8 or them.

#### Cases where compression happens
In the example above nodes are compressed away if the match is shared by two paths.
Consider matching only 4 bits:
1010b output:1
1100b output:2
While individually both contain 5 nodes, combined they only contain 8 nodes. This is because the match for the first bit m[0] = 1 is shared between both paths, and the decision on the second bit m[1] splits into two paths using one node.
Here is an example of the resulting BDD. Note each if-else is a node, additionally output:1 and output:2 are nodes. UNDEF is a special node for undefined space, only one copy exists and we don't count this node.
```
if m[0] = 1b  ->  if m[1] = 1b  ->   if m[2] = 0b  -> if m[3] = 0b -> output:2
else UNDEF                           else UNDEF       else UNDEF
                  else          ->   if m[2] = 1b  -> if m[3] = 0b -> output:1
                                     else UNDEF       else UNDEF
```

Paths with the same action can often be compressed to a single path, for example consider adjacent prefix matches with the same action:
```
192.168.0.0/24 output:1 
192.168.1.0/24 output:1 
```
Are compressed to ```192.168.0.0/23 output:1```, because the decision on the 24th bit is the same (output:1) regardless of the its value. Thus, two BDD's each containing 25 nodes combine to form a BDD with only 24 nodes.

### Combining Exact Matches of Different Fields Good Ordering

When combining exact matches on different fields the story is different because
the matches overlap, consider the matches in the following priority order:

```
TCP_SRC:55341 output:1
TCP_DST:25248 output:2
```

It is important to notice that TCP_DST:25248 won't match packets with TCP_SRC:55341.

```
print_bdd_stats(tcp_src[0] + tcp_dst[0])
... Number of Nodes: 34
... Number of Match()'s: 17
```

And here is the resulting BDD simplified to only the last 4 bits of each match.

![src dst bdd image](images/src_dst_bdd.png)

If we look at the number of nodes it is the number of nodes in each combined (17 + 17). Because the TCP_SRC decision nodes come before TCP_DST in the BDD, this naturally combines nicely. For every node (i.e. each per bit decision) in TCP_SRC if it matches TCP_SRC the path continues with the next TCP_SRC match towards the output:1 action, otherwise the BDD jumps straight to the TCP_DST check.

However, there are 17 Match()'s returned, this is because each bit of TCP_SRC that fails to match makes a unique path through the BDD. One path is {TCP_SRC: 55341}, the next 16 correspond to the correct TCP_DST match and: 1) the 1st bit not matching TCP_SRC {TCP_SRC:0x0/0x8000, TCP_DST: 25248}; 2) the 1st bit matching TCP_SRC but not the 2nd {TCP_SRC:0x8000/0xC000, TCP_DST: 25248} etc.

For an example of a good ordering with a larger number of rules consider combining all in the same order the BDD ordering:
```
print_bdd_stats(tcp_src_bdd + tcp_dst_bdd + udp_src_bdd + udp_dst_bdd)
... Number of Nodes : 439
... Number of Match()'s : 6778416
```
Notice the BDD is fairly small, however the number of paths/Match()'s through it is significantly larger.
Naively reading all paths out of a BDD like this is not efficient.

### Combining Exact Matches of Different Fields Bad Ordering

Now we consider the opposite order:
```
TCP_DST:25248 output:2
TCP_SRC:55341 output:1
```

```
>>> print_bdd_stats (tcp_dst[0] + tcp_src[0])
... Number of Nodes: 50
... Number of Match()'s: 33
```
Here is the resulting BDD simplified to only the last 4 bits of each match.
![dst src bdd image](images/dst_src_bdd.png)

In this case because TCP_DST has higher priority, but is ordered after TCP_SRC in the BDD it is not as efficient. What gets encoded is:
1) A path for the correct TCP_SRC followed by the correct TCP_DST (output:2)
2) The incorrect TCP_SRC (break out for each of the 16 bits) but the correct TCP_DST (output:2)
3) The correct TCP_SRC, but incorrect TCP_DST (break out for each of the 16 bits) (output:1)

The number of paths/matches is 16 (TCP_SRC break outs) + 16 (TCP_DST break outs) + 1 (both correct), and the number of nodes is 16x3 + 2, where the +2 comes from the terminal nodes. And 16 nodes are used in the TCP_SRC match, then another 2x 16 for the TCP_DST one for the case TCP_SRC matched and one for when it doesn't as these have different behaviour.

For an example of a bad ordering with a larger number of rules consider combining all in the opposite order to the BDD ordering:
```
print_bdd_stats(udp_dst_bdd + udp_src_bdd + tcp_dst_bdd + tcp_src_bdd)
... Number of Nodes : 5367
... Number of Match()'s : 30844320
```
The BDD is 12x the correctly ordered case fairly small, and the number of paths is 4.5x. 
Naively reading all paths out of a BDD like this is not efficient.
