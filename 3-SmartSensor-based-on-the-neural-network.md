At this time is neural network made in Pyhton language and consecutive import to MATLAB code. We used LSTM model to predict position of door value. Prediction model shows 8 steps backward. We require to shown this [link](https://www.mathworks.com/support/requirements/python-compatibility.html?fbclid=IwAR18LfWKM8TBlGY6KTiTl2Iy4hesK9OQoIzt2lt_dbPBn9sdltTszqYjuJc) which version of Matlab is compatible with Python version. Inportent!! Matlab function _runpythonfile()_ is able to run in Matlab 2021b and newer one.

***

### Contents
* [About Smart Team](https://github.com/oravec-juraj/vesna/wiki/Smart-Team-Winter-2022)
* [1 On/Off control](https://github.com/oravec-juraj/vesna/wiki/1-On-off-control)
* [2 Review control code](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code)
* [2.1 Errors](https://github.com/oravec-juraj/vesna/wiki/2.1-Errors)
* [2.2 Arduino API Cloud](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud)
* [2.3 External files](https://github.com/oravec-juraj/vesna/wiki/2.3-External-files)
* [3 SmartSensor based on the neural network](https://github.com/oravec-juraj/vesna/wiki/3-SmartSensor-based-on-the-neural-network)
* [4 Documentation](https://github.com/oravec-juraj/vesna/wiki/4-Documentation)
* [List of variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables)

***
# SmartSensor.py
Via file is imported predicting model from Python.

***
# NN_LOAD
File for detecting a door position based on the neural network. M-file consists of [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#nn_load) and a Python function that provides binary door position data (1 -> open, 0 -> closed) predicted by a change in humidity and temperature  values as an output parameter. It requires no input parameters.
### List of used functions
*   read_data     - load and read data from Arduino API Cloud
*   reconnect     - connects to the Arduino API Cloud
***