# Debug Log

1. **IndentationError in model.py**
   - *Problem:* When implementing the VisionEncoder (TODO 20), the `def __init__` method was misaligned, causing a Python indentation error.
   - *Solution:* Fixed the spacing so that `def __init__` had exactly 4 spaces from the left margin.

2. **FileNotFoundError in eval.py**
   - *Problem:* Ran the evaluation command pointing to `ckpts_state/model_final.pt`, but the training script had actually saved the weights to `ckpts_debug/`.
   - *Solution:* Checked the output of the training script and corrected the path in the eval command.

3. **Low Success Rate in Debug Mode**
   - *Problem:* The evaluated success rate was only 5%. 
   - *Solution:* Recognized that this is expected behavior for the `reach2d_debug.yaml` config, which only trains 500 steps without vision. The final full model requires visual conditioning (TODO 20) and a much longer training run.