```
process :

       - if first reading
           - initialize                          [O]
           - return

       - preProcessing                           [O]

       - getIncrementPrior

                     guess_relative_tf_ *IF*
                  /  set using setInitialGuess
           return |
                  \  predict   otherwise         [O]

       - process_impl                            [X]

       - posePlusIncrement                       [X]

       - is_keyframe = isKeyFrame(delta_pose)    [O]

       - if is_keyframe is true

          - isKeyFrame                           [O]

       - if is_keyframe is NOT true

          - isNotKeyFrame                        [O]

       - postProcessing                          [O]
```

[X] Symbol marks the necessity for the derived class to override the function.
[O] Symbol marks the optionality for the derived class to override the function.