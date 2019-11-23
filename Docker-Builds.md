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