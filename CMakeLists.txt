cmake_minimum_version(VERSION 3.15)
project(PHY277Project01)
enable_testing()
#Add the main program
add_test(NAME TestMainXor COMMAND mainXor)
add_executable(mainXor mainXor.cc) 
