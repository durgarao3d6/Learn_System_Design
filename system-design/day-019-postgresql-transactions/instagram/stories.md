# Stories — Day 019

Poll: Would you use separate read and write queries for stock? Yes / Only with protection

Quiz: Two buyers both read stock=1. Which design prevents overselling in the shown case? A) Cache stock B) Atomic conditional update C) More API workers. Answer: B.

Prediction: If stock is 0 after a competing committed update, how many rows match WHERE stock > 0? Answer: zero. Do not create the order.
