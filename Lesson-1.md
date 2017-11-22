##### error when running `vgg = Vgg16()`  
`ValueError: Negative dimension size caused by subtracting 2 from 1 for 'max_pooling2d_2/MaxPool' (op: 'MaxPool') with input shapes: [?,1,112,128]`   
* Beware of input dimension order. Theano and TensorFlow act diffently!
* this model is pretrained in theano way. Image channel are in col 0 of the matrix input (width and height are in cols 1 and 2)
* tensorflow use matrix input like [width, height, channels]
   * input_shape=(3,224,224) is for "theano"
   * input_shape=(224,224,3) is for "tensorflow".

* Specify the dim_ordering in your model like so: `model.add(MaxPooling2D(pool_size=(2, 2), data_format="channels_first")` [keras 2 syntax] or `model.add(MaxPooling2D(pool_size=(2, 2), dim_ordering="th"))` [keras 1 syntax]
* + an other patch to test 
`from keras import backend as K
K.set_image_dim_ordering('th')`
