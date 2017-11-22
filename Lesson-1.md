##### error when running `vgg = Vgg16()`
ValueError: Negative dimension size caused by subtracting 2 from 1 for 'max_pooling2d_2/MaxPool' (op: 'MaxPool') with input shapes: [?,1,112,128].
Beware of input dimension order. Theano and TensorFlow act diffently!
Check 
image_dim_ordering tu et non pas Tf