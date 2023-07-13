# Release testing of chipStar 1.0

Current milestone blockers [here.](https://github.com/CHIP-SPV/chipStar/milestone/2)

Detailed build instructions [are here.](https://github.com/CHIP-SPV/chipStar/blob/Release-1.0/README.md)

Note that only LLVM 15.0 and 16.0 are officially supported by this release.

Please add your results to the test log below, create a github issue, or notify chipStar developers.
In addition to running check.py tests on the build dir, please test also the installation by compiling a CUDA/HIP program of interest using the installed hipcc and running the resulting binary.

## 1.0 release candidate 1

date        | tester  | OS       | CHIP Backend | Hardware                            | LLVM version | Tests ran | results      | notes
---         | ---     | ---      | --------     | ------                              | ------------ | --------- | ------------ | ------
2023-07-13  | Pekka   | Ubuntu 22.04.2 LTS | level0   | Intel(R) Data Center GPU Max 1100 (Intel Dev Cloud) | 16.0.5       | check.py  | [31 tests failed](https://github.com/CHIP-SPV/chipStar/issues/539) out of 957             | [Debug build](https://github.com/CHIP-SPV/chipStar/issues/538) was the default



##### Known Issues / Flaky Tests

Test Name            | Failure Environment/Configuration | Notes
-------------------- | ----------------------------------| ---------------------------------------
