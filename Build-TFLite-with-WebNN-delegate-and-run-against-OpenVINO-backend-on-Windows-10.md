### Build steps

Build WebNN-native with OpenVINO backend by following the [build instructions](https://github.com/webmachinelearning/webnn-native#build-and-run).

Get the code of TFLite with WebNN delegate
```shell
> git clone https://github.com/huningxin/tensorflow.git
```

Make sure the branch is `webnn_delegate`
```shell
> cd tensorflow
> git branch
* webnn_delegate
```

Setup `WEBNN_NATIVE_DIR` environment variable that points to the output folder of WebNN-native build, e.g.

**Note:** please use '/' separator instead of '\\'.
```shell
> set WEBNN_NATIVE_DIR=<path_to_webnn-native>/out/Release/
```

Please read TFLite [CMake build instructions](https://www.tensorflow.org/lite/guide/build_cmake), to build TFLite benchmark model tool with WebNN delegate, please specify `-DTFLITE_ENABLE_WEBNN=ON`, e.g.
```shell
> mkdir build_tflite
> cd build_tflite
> cmake ..\tensorflow\tensorflow\lite -DTFLITE_ENABLE_WEBNN=ON
> cmake --build . -j -t benchmark_model
```

**Note:** there is an issue to build Release by cmake on Windows 10. to build Release, open the solution file (`tensorflow-lite.sln`) in build folder by Visual Studio.
**Note:** cannot build `lable_image` on Windows.

### Run benchmark

Before run benchmark, please make sure the dependent DLLs of WebNN-native are in the path, e.g.
```shell
> set PATH=<path_to_webnn-native>\out\Release;%PATH% 
```

Then run `benchmark_model` with WebNN delegate, e.g.
```shell
.\tools\benchmark\Release\benchmark_model.exe --graph=<path>\mobilenet_v2_1.0_224_1_metadata_1.tflite --use_webnn=true
```

Options related to webnn
```shell
--use_webnn=false                  	bool	optional	use WebNN
--webnn_device=0                   	int32	optional	WebNN device (0:default, 1:gpu, 2:cpu)
```
