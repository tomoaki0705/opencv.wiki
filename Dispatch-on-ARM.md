# Basic
the options are
* ```CPU_BASELINE```
* ```CPU_DISPATCH```

The options for 
* ARM 32bit
  * ```VFPV3```
  * ```NEON```
  * ```FP16```
* ARM 64bit
  * ```NEON```
  * ```FP16```

Let's check what will happen on ARM

# Some settings in CMakeLists.txt
 * ```ENABLE_NEON``` get initialized by value of ```NEON``` on [line 305](https://github.com/tomoaki0705/opencv/blob/9fa90c88518324fc5a0da4bcf970b17f53bf9ab6/CMakeLists.txt#L305)
 * ```ENABLE_VFPV3``` get initialized as ```OFF``` on [line 306](https://github.com/tomoaki0705/opencv/blob/9fa90c88518324fc5a0da4bcf970b17f53bf9ab6/CMakeLists.txt#L306)
```.cmake
OCV_OPTION(ENABLE_NEON  "Enable NEON instructions"      "${NEON}" IF CMAKE_COMPILER_IS_GNUCXX AND (ARM OR AARCH64 OR IOS) )
OCV_OPTION(ENABLE_VFPV3 "Enable VFPv3-D32 instructions" OFF  IF CMAKE_COMPILER_IS_GNUCXX AND (ARM OR AARCH64 OR IOS) )
```
 * ```OCV_OPTION``` is defined in [OpenCVUtils.cmake](https://github.com/tomoaki0705/opencv/blob/9fa90c88518324fc5a0da4bcf970b17f53bf9ab6/cmake/OpenCVUtils.cmake#L411)

# ```CPU_ADD_OPTIMIZATIONS```
 * in [OpenCVCompilerOptimizations.cmake](https://github.com/tomoaki0705/opencv/blob/9fa90c88518324fc5a0da4bcf970b17f53bf9ab6/cmake/OpenCVCompilerOptimizations.cmake#L30), ```NEON```, ```VFPV3``` and ```FP16``` is added to ```CPU_ADD_OPTIMIZATIONS```
```.cmake
set(CPU_ALL_OPTIMIZATIONS "SSE;SSE2;SSE3;SSSE3;SSE4_1;SSE4_2;POPCNT;AVX;FP16;AVX2;FMA3") # without AVX512
list(APPEND CPU_ALL_OPTIMIZATIONS NEON  VFPV3 FP16)
list(REMOVE_DUPLICATES CPU_ALL_OPTIMIZATIONS)
```

# check by ```ocv_optimizations_process_obsolete``` option
 * macro [```ocv_optimization_process_obsolete_option```](https://github.com/tomoaki0705/opencv/blob/9fa90c88518324fc5a0da4bcf970b17f53bf9ab6/cmake/OpenCVCompilerOptimizations.cmake#L50-L67) is called at [line 79](https://github.com/tomoaki0705/opencv/blob/9fa90c88518324fc5a0da4bcf970b17f53bf9ab6/cmake/OpenCVCompilerOptimizations.cmake#L79)
 * the condition [```if(${legacy_flag})``` is probably typo of ``` if(${${legacy_flag}})```](https://github.com/tomoaki0705/opencv/blob/9fa90c88518324fc5a0da4bcf970b17f53bf9ab6/cmake/OpenCVCompilerOptimizations.cmake#L57)

# Correct option
 * on ARM32bit
   * ```-DCPU_BASELINE=FP16``` which fails somehow
 * on aarch64 (ARM64bit)
   * ```-DCPU_BASELINE=FP16``` which fails also
 * even passing above options, ```ocv_is_optimization_in_list``` function cases a problem
 * on line xxx there is following line
```cmake
    ocv_is_optimization_in_list(__is_from_baseline ${OPT} ${CPU_BASELINE_REQUIRE})
```
 * no CPU_BASELINE_REQUIRE is empty (somehow) on ARM so 

```
   macro ocv_optimization_process_obsolete_option is called and ENABLE_NEON activates/deactivates the NEON flag,
   This is for the backward compatibilty, but since Aarch64 supports NEON as a part of instruction set, probaly, this should not happen on Aarch64.
   at some place, ENABLE_NEON is set to OFF, so NEON goes to CPU_BASELINE_DISABLE
   the line of if(${legacy_flag}) seems wrong, since this only checks the strings of ${legacy_flag}, if it's checking the value of the variable, it should be ${${legacy_flag}} 


  implies options are passed in OpenCVCompilerOptimizations.cmake
  This tells cmake which compiler option requires another option to be activated

```