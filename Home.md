### Welcome to the Erandom-Lib wiki!
i will show you some examples of use
let start with the first namespace(and the name of the lib) Erandom!

how to use
`#include <Erandom.hpp>
#include <iostream>
#include <vector>
int main() {
  std::vector<std::string> Fruits = {"Apple", "Banana", "Orange"}; //Create an vector(the type doesn’t matter)
  std::string random_fruit = Erandom::randomChoice(Fruits); //The function will return one of the values
  std::cout << "The random fruit is :" << random_fruit << std::endl; //will print the message and the random fruit
  return 0;
}
`

Soon I will add how to use more other functions of this lib
