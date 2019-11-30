# Outline
- Tensorflow Container
- Sagemaker RL Container

# Tensorflow Container
In `sagemaker-tensorflow-container` folder, and it is a build of all the tensorflow components with the sageamaker framework installed as well. It uses the python build of the folder as an argument to the docker build.

You can build the python folder with `python3 setup.py sdist`, which creates a tar in the dist folder. You can then build the docker image with something like `docker build -f Dockerfile.cpu --build-arg framework_support=sagemaker_tensorflow_container-2.0.0.tar.gz -t crr0004/sagemaker-tensorflow-container:base_v1.1 .`, just remember to copy the tar into the docker folder.

# Sagemaker RL Container
In `sagemaker-rl-container` folder, and this overrides a lot of what is going on in the sagemaker-tensorflow-container but still uses parts of it. Ideally this would be cleaned up and be the only image to build but I haven't got that far yet. The folder contains 4 docker build files, which are used to build for different tensorflow configurations. This uses the argument `sagemaker_container` as a build argument, which is a build of the `sagemaker-containers` folder with `python3 setup.py sdist`.
 
## Docker file description
- Sagemaker-rl.docker - CPU
- Sagmaker-rl-amd.docker - AMD GPU
- Sagemaker-rl-nvidia.docker - NVIDIA GPU
- Sagemaker-with-coachrl.docker - Local override of Intel Coach.

# Intel Coach Override
There is a docker build file to override the intel_coach version installed in the compute container. I have done this because intel_coach does lack some features and has some bugs which need fixing. Recently I have added correct tensorboard output for the clippedppo agent. To build this image, take the usual `_v1.1` images like `crr0004/sagemaker-rl-tensorflow:nvidia_v1.1`, and retag it to `crr0004/sagemaker-rl-tensorflow:coach0.11-cpu-py3`, with `docker tag crr0004/sagemaker-rl-tensorflow:nvidia_v1.1 crr0004/sagemaker-rl-tensorflow:coach0.11-cpu-py3`. Then run the build `docker build -f Sagemaker-with-coachrl.docker -t crr0004/sagemaker-rl-tensorflow:nvidia_coach_v1.1 .`, you will also need to include the needed tar images, below is an example command sequence.

```
# Currently this is only on my branch until it is stable enough for master
git checkout crr_dev
docker pull crr0004/sagemaker-rl-tensorflow:nvidia_v1.1
docker tag crr0004/sagemaker-rl-tensorflow:nvidia_v1.1 crr0004/sagemaker-rl-tensorflow:coach0.11-cpu-py3
(cd intel_coach; python3 setup.py sdist)
cd sagemaker-rl-container
cp ../intel_coach/dist/*.tar.gz ./
docker build -f Sagemaker-with-coachrl.docker -t crr0004/sagemaker-rl-tensorflow:nvidia_coach_v1.1 .
# Oneliner from rl_coach
(cd ../intel_coach/; python setup.py sdist; cp dist/*.tar.gz ../sagemaker-rl-container/); (cd ../sagemaker-rl-container/; docker build -f Sagemaker-with-coachrl.docker -t sagemaker-rl-tensorflow:coach .)
```

I have also modified the default `rl_coach/src/markov/sagemaker_graph_manager.py` to have `vis_params.tensorboard=True` set. Also remember to update the `rl_coach/rl_deepracer_coach_robomaker.py#L107` to use your updated image.

You can view tensorboard with a command like `tensorboard --logdir robo/container/`.

The Tensorboard will then look like this ![tensorboard preview](https://i.imgur.com/kCIEO2y.png)
