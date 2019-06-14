## FAQ and Issues
## 1
_Got exception while downloading checkpoint An error occurred (404) when calling the HeadObject operation: Not Found when starting sagemaker_

This is might be caused by the sagemaker container looking for a pretrained model, you need to comment out the two hyperparameters inside rl_deepracer_coach_robomaker.py to stop it looking for a pretrained model. See Issue #2 for more info