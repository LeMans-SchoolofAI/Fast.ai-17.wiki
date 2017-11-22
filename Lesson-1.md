##### error when running `vgg = Vgg16()`  
`ValueError: Negative dimension size caused by subtracting 2 from 1 for 'max_pooling2d_2/MaxPool' (op: 'MaxPool') with input shapes: [?,1,112,128]`   
* Beware of input dimension order. Theano and TensorFlow act diffently!
[* Check `.keras/keras.json`]
* Specify the dim_ordering in your model like so: model.add(MaxPooling2D(pool_size=(2, 2), dim_ordering="th"))
