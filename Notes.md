1. Changing top_k parameter for GPT-2_predict we get different network outputs. But the speed doesn't differ if top_k=1 is changed to top_k=20 for example.

2. It is interesting that GPT-2 or BERT while generating text make the lookup among vocabulary, though first n tokens have biased semantics.