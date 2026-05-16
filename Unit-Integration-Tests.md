# There is a prefab that was created to run the unit/integration tests.
* It is called "Unit and Integration Tester"
* The script attached to it is what runs the tests
* The node needs to be in the scene called "Main Gameplay Loop"
> * Specifically, it needs to be a direct child of the root node to avoid any mishaps that could happen with nodes being removed and placed
* You need to toggle the runTests boolean value to enable or disable the unit tests which is located on that same node
* As of now, you currently need to take the output from the terminal and copy and paste it into the results.txt file in the "Unit and Integration Test Results" folder