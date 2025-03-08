# Topology Options

In gem5 CHI supports three classes of topologies:
* Crossbar
* Pt2Pt
* CustomMesh

CustomMesh means that the topology is loaded from a file describing the interconnect configuration.

gem5 includes an example 2x4 custom mesh topology file (2x4.py) which defines the locations of node types in the mesh pattern, primarily RNFs for processors, HNFs for directories and system-level caches (SLCs) and main memory SNFs for memory controllers.

Mesh dimensions are defined as rows and columns:
```
class NoC_Params(CHI_config.NoC_Params):
    num_rows = 2
    num_cols = 4
```

and which then implies mesh position numbers:
```
 0 --- 1 --- 2 --- 3
 |     |     |     |
 4 --- 5 --- 6 --- 7
```
from here nodes are mapped onto the mesh, for example RNFs (processors) are mapped to the inside positions:
```
class CHI_RNF(CHI_config.CHI_RNF):
    class NoC_Params(CHI_config.CHI_RNF.NoC_Params):
        router_list = [1, 2, 5, 6]
```
along with HNFs:
```
class CHI_HNF(CHI_config.CHI_HNF):
    class NoC_Params(CHI_config.CHI_HNF.NoC_Params):
        router_list = [1, 2, 5, 6]
```
and curiously the default main memory SNFs allocated on the left-hand side:
```
class CHI_SNF_MainMem(CHI_config.CHI_SNF_MainMem):
    class NoC_Params(CHI_config.CHI_SNF_MainMem.NoC_Params):
        router_list = [0, 4]
```
so there is some imbalance here as RNFs towards the left (positions 1 and 5) will have lower latency memory access compared to the RNFs towards the right (positions 2 and 6).

So combining all the information from the 2x4 NOC config we can visualize the topology with nodes placed:
![image](https://github.com/user-attachments/assets/e0e95ea9-278f-4e87-b920-677621808cd5)
(note that boot mem was intentionally not depicted in this diagram)
