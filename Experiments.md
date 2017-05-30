Documentation and results of experiments conducted.

Following experiments are based on
## Rocktaschel_50_100_bag_of_words_LSTM_Unrelated

## Rocktaschel_50_100_bag_of_sentences_LSTM_Unrelated

## Rocktaschel_50_100_bag_of_words_LSTM_Stance

## Rocktaschel_50_100_bag_of_sentences_LSTM_Stance
### Iteration 1: Sentence Encoding - last attended word encoding
                  agree_vs_all    disagree_vs_all    discuss_vs_all    agree_vs_disagree    disagree_vs_discuss    discuss_vs_agree
--------------  --------------  -----------------  ----------------  -------------------  ---------------------  ------------------
Optimal epoch:       58                 58                61                   61                     60                  47
f_score               0.923706           0.804954          0.967814             0.808383               0.964072            0.961801
Loading model parameters @  58
Compiling model: 
-------------------------------------------------------------
|           | unrelated |   agree   | disagree  |  discuss  |
-------------------------------------------------------------
| unrelated |     0     |     0     |     0     |     0     |
-------------------------------------------------------------
|   agree   |     0     |    678    |    23     |    35     |
-------------------------------------------------------------
| disagree  |     0     |    34     |    131    |     3     |
-------------------------------------------------------------
|  discuss  |     0     |    23     |     4     |   1755    |
-------------------------------------------------------------
Score: 2139.5 out of 2240.5	(95.49207766123634%)
### Iteration 2: Sentence Encoding - average over all attended word encodings
### Iteration 3: Sentence Encoding - LSTM

## Bilateral_Rocktaschel_50_100_bag_of_sentences_LSTM_Stance

## Rocktaschel_50_100_bag_of_sentences_LSTM_MultiTask

