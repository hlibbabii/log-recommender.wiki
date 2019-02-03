## Language model building

#### Neural network architecture}

##### embedding vector size (es)

##### number of hidden nodes (nh)

##### number of layers (nl)

#### Learning rate

- n :
- len:
- mult:

#### Training algorithm


In order for the loss function to converge faster to the minimum, the Adam optimizer \cite{adam2014} is used. The hyperparameters that are passed to Adam are exponential decay rates for the moment estimates $\beta_1$ and $\beta_2$. 

All the models are trained with $\beta_1 = 0.7, \beta_2 = 0.99$.

"clip": 
"reg-fn": "alpha": 2, "+beta": 1, , 
"wds": 1e-06, 

#### Dropouts

- outi
- out
- w
- oute
- outh

#### Other params

##### batch size (bs)

##### Back propagation through time (bptt)



Having fixed backpropagation sequence length prevents from using all the data efficiently. In case when the total number of tokens in the dataset is divisible by the fixed backpropagation sequence fixed\_bptt, every $n$ * fixed\_bptt + 1 wont have any tokens to backpropagate into \cite{merity2017regularizing}.

That is why fastai \cite{fastailib} uses use variable length backpropagation sequences \cite{merity2017regularizing}.


\section{Lang model metrics}
\label{ch:lang_model_metrics}

\paragraph{Entropy}

\paragraph{Mrr}

"training metrics": "accuracy", "mrr
