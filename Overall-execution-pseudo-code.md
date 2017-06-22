```
process :

       - if first reading
           - initialize                         [O]
           - return

       - preProcessing                          [O]

       - predict                                [O]

       - process_impl                           [X]

       - is_keyframe = isKeyFrame(delta_pose)   [O]

       - if is_keyframe is true

          - isKeyFrame                          [O]

       - if is_keyframe is \b not true

          - isNotKeyFrame                       [O]

       - postProcessing                         [O]
```

[X] Symbol marks the necessity for the derived class to override the function.<br>
[O] Symbol marks optionality for the derived class to override the function.