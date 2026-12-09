# pf-prediction-gnn
Learning project built on the SNAP Protein–Protein Interaction dataset using Graph Neural Networks (GNN) to predict 121 protein functions from protein-protein interaction networks from their features and interaction networks.

The baseline reached 0.60 micro-F1 but left about 15 of 121 functional categories effectively unpredicted. Adding residual connections, LayerNorm and longer training raised micro-F1 to 0.98, with every label above 0.93 F1
