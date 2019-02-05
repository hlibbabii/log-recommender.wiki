## Transfer Learning

Transfer learning techniques appeared to be effective in Computer Vision [...], whereas applying these techniques to NLP tasks until recent time did not seem to show great results [...].

[Ulmfit] proposes a Universal Language Model Fine-tuning for Text Classification [Ulmfit] which can be used to solve any NLP classification task having a limited amount of labeled data. 

.This method consists of 3 stages:

. General-Domain LM pretraining;
. Target task LM fine-tuning;
. Target task classifier fine-tuning.

When training a classifier using pretrained LM, we use techniques proposed by [Ulmfit].

#### Discriminative fine-tuning

Different layers of the deep neural network capture different information. Moreover, the earlier layers contain more general knowledge [How transferable are features]. To solve the target task, some layers of the pretrained network need to be adjusted more than others. For that discriminative learning rates are used.


$$ \theta_t^l=\theta_{t-1}^l-\eta^l*\delta_{\theta^l}*J(\theta) $$

In this way, the first layers are trained slowly, which prevents the model from forgetting that general information which it learned during pretraining. The last layers, which contain more task-specific weight have to be trained to a bigger extent and therefore are trained more aggressively to converge faster.

#### Concat pooling

[[ Describe what they do in ulmfit]]

For some logging-classification tasks such as determining the log position and the log severity, we suppose that the last output from LSTM with BPTT equal to the length of the input sequence will contain all needed information.

#### Gradual unfreezing

Another technique that can prevent forgetting of what the model learn during pretraining is gradual unfreezing. By frozen layer, we understand the layer which weights are not being changed. That is how we proceed during gradual unfreezing. First, we freeze all the layers. Then we unfreeze the last layer and train the model. Then we unfreeze the second layer from the end, freeze the model again, and so on. Analogously, to using differential learning rates, it allows training different layers to different extend. 

#### BPTT for Text Classification (BPT3C)



#### References

Ulmfit

How transferible are features in nn
