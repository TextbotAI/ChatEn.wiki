1. Changing top_k parameter for GPT-2_predict we get different network outputs. But the speed doesn't differ if top_k=1 is changed to top_k=20 for example.

2. It is interesting that GPT-2 or BERT while generating text make the lookup among vocabulary, though first n tokens have biased semantics.

3. Universal Sentence Encoding (USE) gives us one 512-dim vector to represent sentence distributive semantics. It is very good for RuSQuAD and could be used for chatbots.

Links: https://tfhub.dev/google/universal-sentence-encoder-multilingual-qa/1