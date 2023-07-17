# Release testing of chipStar 1.0

Current milestone blockers [here.](https://github.com/CHIP-SPV/chipStar/milestone/2)

Detailed build instructions [are here.](https://github.com/CHIP-SPV/chipStar/blob/Release-1.0/README.md)

Note that only LLVM 15.0 and 16.0 are officially supported by this release.

Please add your results to the test log below, create a github issue, or notify chipStar developers.
In addition to running check.py tests on the build dir, please test also the installation by compiling a CUDA/HIP program of interest using the installed hipcc and running the resulting binary.

## 1.0 release candidate 3

date        | tester  | OS       | CHIP Backend | Hardware                            | LLVM version | Tests ran | results      | notes
---         | ---     | ---      | --------     | ------                              | ------------ | --------- | ------------ | ------
2023-07-17  | mbabej   | Ubuntu 22.04.2 LTS | level0   | Intel(R)  UHD Graphics 770 | 15.0.7       | check.py igpu level0 | 1 tests failed out of 956 | vadd_hip fails
2023-07-17  | mbabej   | Ubuntu 22.04.2 LTS | opencl   | Intel(R)  UHD Graphics 770 | 15.0.7       | check.py igpu opencl | 1 tests failed out of 957 | vadd_hip fails
2023-07-17  | mbabej   | Linux Mint 21 | level0   | Intel(R) Arc(TM) A750 | 15.0.7       | check.py dgpu level0 | 0 tests failed out of 953 |
2023-07-17  | mbabej   | Linux Mint 21 | opencl   | Intel(R) Arc(TM) A750 | 15.0.7       | check.py dgpu opencl | 0 tests failed out of 904 |
2023-07-17  | mbabej   | Ubuntu 22.04.2 LTS | level0   | i7 1185-G7 / Intel(R) Iris(R) Xe | 15.0.7       | check.py igpu level0 | 0 tests failed out of 956 |
2023-07-17  | mbabej   | Ubuntu 22.04.2 LTS | opencl   | i7 1185-G7 / Intel(R) Iris(R) Xe | 15.0.7       | check.py igpu opencl | 0 tests failed out of 957 |
2023-07-17  | mbabej   | Ubuntu 22.04.2 LTS | level0   | i7 1185-G7 / Intel(R) Iris(R) Xe | 16.0.0       | check.py igpu level0 | 1 tests failed out of 956 | vadd_hip fails
2023-07-17  | mbabej   | Ubuntu 22.04.2 LTS | opencl   | Intel(R) Core(TM) i9-12900 | 15.0.7       | check.py cpu opencl | 1 tests failed out of 952 | vadd_hip fails
2023-07-17  | pjaaskel | Ubuntu 22.04.2 LTS | opencl   | Intel(R) Data Center GPU Max 1100 (Intel Dev Cloud) | 16.0.5       | check.py  | [12 tests failed](https://github.com/CHIP-SPV/chipStar/issues/552) out of 908 | 
2023-07-17  | pjaaskel | Ubuntu 22.04.2 LTS | level0   | Intel(R) Data Center GPU Max 1100 (Intel Dev Cloud) | 16.0.5       | check.py  | [18 tests failed](https://github.com/CHIP-SPV/chipStar/issues/553) out of 957 | 
2023-07-17  | mbabej | SLES 15 SP3 | level0   | Intel(R) Data Center GPU Max 1550 | 16.0.5       | check.py dgpu level0 | 17 tests failed out of 953 | 
2023-07-17  | mbabej | SLES 15 SP3 | opencl   | Intel(R) Data Center GPU Max 1550 | 16.0.5       | check.py dgpu opencl | 8 tests failed out of 904 | 

## 1.0 release candidate 2

date        | tester  | OS       | CHIP Backend | Hardware                            | LLVM version | Tests ran | results      | notes
---         | ---     | ---      | --------     | ------                              | ------------ | --------- | ------------ | ------
2023-07-14  | pjaaskel | Ubuntu 22.04.2 LTS | opencl   | Intel(R) Data Center GPU Max 1100 (Intel Dev Cloud) | 16.0.5       | check.py  | [13 tests failed](https://github.com/CHIP-SPV/chipStar/issues/548) out of 908 | 
2023-07-14  | pjaaskel | Ubuntu 22.04.2 LTS | level0   | Intel(R) Data Center GPU Max 1100 (Intel Dev Cloud) | 16.0.5       | check.py  | [18 tests failed](https://github.com/CHIP-SPV/chipStar/issues/549) out of 957 | 


## 1.0 release candidate 1

date        | tester  | OS       | CHIP Backend | Hardware                            | LLVM version | Tests ran | results      | notes
---         | ---     | ---      | --------     | ------                              | ------------ | --------- | ------------ | ------
2023-07-12  | mbabej   | Ubuntu 22.04.2 LTS | level0   | Intel(R)  UHD Graphics 770 | 15.0.7       | libCEED / `make BACKENDS=/gpu/hip/ref test`  |  all tests PASS  | libCEED built against installed chipStar
2023-07-13  | pjaaskel   | Ubuntu 22.04.2 LTS | level0   | Intel(R) Data Center GPU Max 1100 (Intel Dev Cloud) | 16.0.5       | check.py  | [31 tests failed](https://github.com/CHIP-SPV/chipStar/issues/539) out of 957             | [Debug build](https://github.com/CHIP-SPV/chipStar/issues/538) was the default
2023-07-13  | pjaaskel | Ubuntu 22.04.2 LTS | opencl   | Intel(R) Data Center GPU Max 1100 (Intel Dev Cloud) | 16.0.5       | check.py  | [5 tests failed](https://github.com/CHIP-SPV/chipStar/issues/555) out of 908 | [542](https://github.com/CHIP-SPV/chipStar/issues/542), Vecadd built with installed hipcc             

##### Known Issues / Flaky Tests

Test Name            | Failure Environment/Configuration | Notes
-------------------- | ----------------------------------| ---------------------------------------
vadd_hip             | Ubuntu 22.04 + Intel i9-12900     | known issue in the test