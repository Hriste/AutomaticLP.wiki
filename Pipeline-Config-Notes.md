# Pipeline Config Notes

Note on pipeline configuration fields

I've started off using the SSD Mobilenet sample network from the [TensorFlow Object detection model zoo](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md) there are also sample templates for ResNet and RCNNs

## Image Resizer
This is a fixed shape resizer, it *stretches* the input image to the specific height and width
    > image_resizer {
>       fixed_shape_resizer {
>         height: 300
>         width: 300
>       }  

This is a keep aspect ratio resizer, it resizes the input image keeping the aspect ratio to satisfy the minimum and maximum size constraints. Pad to max dimensions pads the resized image with zeros to the bottom and right. 
    > image_resizer {
>       keep_aspect_ratio_resizer {
>         min_dimension: 600
>         max_dimension: 1024
>         pad_to_max_dimensions: true
>       }   

## Max Number of boxes
"Images in a typical detection dataset have variable number of groundtruth boxes and associated classes. Setting max_number_of_boxes to a large enough number in the train_input_reader and eval_input_reader pads the groundtruth tensors with zeros to a static shape. Padded groundtruth tensors are correctly handled internally within the model." [source](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tpu_compatibility.md) 

*not sure I follow this entirely but possibly could be used to limit to 7 detections*

    train_input_reader: {
      tf_record_input_reader {
        input_path: "PATH_TO_BE_CONFIGURED/mscoco_train.record-?????-of-00100"
      }
      label_map_path: "PATH_TO_BE_CONFIGURED/mscoco_label_map.pbtxt"
      max_number_of_boxes: 200
    }

    eval_input_reader: {
      tf_record_input_reader {
        input_path: "PATH_TO_BE_CONFIGURED/mscoco_val.record-?????-of-0010"
      }
      label_map_path: "PATH_TO_BE_CONFIGURED/mscoco_label_map.pbtxt"
      max_number_of_boxes: 200
    }

## Metrics
Tensorflow object detection API supports several object detection evaluation protocols - by default I think COCO is used (from what I can tell but these can be explicitly called out).  
[See This](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/evaluation_protocols.md)

## References
[Notes on Resizing](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tpu_compatibility.md)




