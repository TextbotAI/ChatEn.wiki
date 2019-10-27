1. XLNet is better than GPT-2 because it takes permutations into account? Permutations give us an opportunity to include our own tokens into network output.

2. Using GPT-2 we can only predict next token. Using BERT we can only guess the missed token. Ideally we should be able to predict the next segment and to guess the missed segment. Using GPT-2 for controlled text generation we can replace the (n+k)-th token with the token we need using the top_k gen function of keras-gpt-2. But how to guess the tokens between n and n+k if GPT-2 can't do it?

3. Is it possible to fine-tune GPT-2 for segment prediction?