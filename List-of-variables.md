All type of variables used in each M-files can be find in this section.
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

# VESNA_CONTROL
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code#vesna_control) of the script.
### Variables

_control script_

* count         - iteration cycle number. Used in function/s fanM.m,
                       anomalies.m.
* e_p           - initialization of control error. Used in function/s
                       heatM.m.
* u_p           - initialization of control input. Used in function/s
                       heatM.m.
* t_h           - current time hour. Used in function/s lightM.m,
                       heatM.m, anomalies.m.
* time1         - initialization of elapsed time.
* time2         - ETL elapsed time in script operation mode.

_load_data_

*  time_up       - time to switch off daylight lighting and switch to
                       night temperature control. Used in function/s
                       lightM.m, heatM.m, anomalies.m.
* time_down     - time to switch on daylight lighting and switch to
                       day temperature control. Used in function/s
                       lightM.m, heatM.m, anomalies.m.
* light_on      - turn on the light. Used in function/s lightM.m,
                       anomalies.m.
* light_off     - turn off the light. Used in function/s lightM.m,
                       anomalies.m.
* light_int     - minimum permitted light intensity. Used in
                       function/s lightM.m, anomalies.m.
* t_max         - maximum permitted temperature in the greenhouse
                       (regulated by a fan). Used in function/s fanM.m,
                       anomalies.m.
*  w_day         - daytime temperature setpoint. Timed by 'time_down'
                       & 'time_up'. Used in function/s heatM.m.
*  w_night       - night-time temperature setpoint. Timed by 'time_up'
                       & 'time_down'. Used in function/s heatM.m.
* fan_on        - turn on the fan. Used in function/s fanM.m,
                       anomalies.m.
*  fan_off       - turn off the fan. Used in function/s fanM.m,
                       anomalies.m.
* h_max         - maximum permitted humidity in the greenhouse
                       (regulated by humidifier). Used in function/s
                       humidM.m, anomalies.m.
*  h_min         - minimum permitted humidity in the greenhouse
                       (regulated by humidifier). Used in function/s
                       humidM.m, anomalies.m.
*  hum_on        - turn on the humidifier. Used in function/s
                       humidM.m, anomalies.m.
*  hum_off       - turn off the humidifier. Used in function/s
                       humidM.m, anomalies.m.
*  samp          - sampling period.
*  door_val      - door opening position. Used in function/s doorM.m,
                       send_data.m.
*  light_val     - light intensity. Used in function/s lightM.m,
                       anomalies.m.
*  T_top         - temperature at the top of the greenhouse. Used in
                       function/s heatM.m.
*   T_bot         - temperature at the bottom of the greenhouse. Used
                       in function/s heatM.m.
*  hum_bme       - humidity measured by BME680 sensor. Used in
                       function/s humidM.m.
*  hum_dht       - humidity measured by DHT11 sensor. Used in
                       function/s humidM.m.

_doorM_

*  skip          - skip current control period.

_lightM_

*  light_S       - control input for on/off lighting control. Used in
                       function/s send_data.m, anomalies.m.

_heatM_

*  temp_S        - control input for PID controller type temperature
                       control. Used in function/s send_data.m.
*  t_val         - average value of the temperature in the greenhouse.
                       Used in function/s fanM.m, anomalies.m.

_humidM_

* hum_S         - control input for on/off humidity control. Used in
                       function/s send_data.m, anomalies.m.
*  hum_val       - average value of the humidity in the greenhouse.
                       Used in function/s anomalies.m.

_fanM_

*  fan_S         - control input for on/off ventilation control. Used
                       in function/s send_data.m, anomalies.m.

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).
***
# VESNA_INIT
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code#VESNA_INIT) of the script.
### Output variables
*   count         - Vesna control iteration period
*   e_k1          - control error in k-1 period
*   e_k2          - control error in k-2 period
*   id            - summarization data ID specification
*   soil_min      - minimum preferred soil humidity
*   u_k1          - control input in k-1 period

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).
***
# Plant_set
### Input variables
*   id            - plant ID
*   time_down     - daytime control start

### Output variables
*   hum_max       - maximum preferred humidity
*   hum_min       - minimum preferred humidity
*   time_up       - night-time control start
*   t_max         - maximum preferred temperature
*   w_day         - daytime temperature setpoint
*   w_night       - night-time temperature setpoint

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).
***
# Door
### Input variables
*   doorNN        - door opening position - neural network data
*   door_val      - door opening position

### Output variables
*   skip          - manipulate Vesna control loop

Back to [description](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code#door) of the script.


### Output variables
*   skip          - command to turn off the Vesna regulation (activated by
                   the presence of an open door).

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).
***
# Fan
Back to [description](https://github.com/jozef1v/SmartTeam/wiki/2-Review-control-code#fan) of the script.
###  Input variables
*   count         - Vesna control iteration period
*   fan_off       - turn off the fan
*   fan_on        - turn on the fan
*   T_avg         - temperature mean value
*   t_max         - maximum preferred temperature
*   vent_duration - ventilation duration
*   vent_start    - ventilation period 

### Output variables
*   countN        - 'count' variable update
*   u             - fan control input

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).
***
# Heat
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code#heat) of the script.
### Input variables
*   e_p           - temperature control error in k period
*   T_bot         - temperature (bottom of the greenhouse)
*   t_h           - current time hour
*   time_down     - daytime control start
*   time_up       - night-time control start
*   T_top         - temperature (top of the greenhouse)
*   u_p           - temperature control input in k period
*   w_day         - daytime temperature setpoint
*   w_night       - night-time temperature setpoint

### Output variables
*   e             - temperature control error in k period
*   e_pN1         - update temperature control error in k-1 period
*   e_pN2         - update temperature control error in k-2 period
*   t_val         - mean temperature
*   u             - temperature control input in k period
*   u_pN1         - update temperature control input in k-1 period

### Local variables
*  w             - temperature setpoint in k period

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# Humidity
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code#humidity) of the script.
###  Input variables
*   h_max         - maximum preferred humidity
*   h_min         - minimum preferred humidity
*   HUM_bme       - humidity (BME680 sensor)
*   HUM_dht       - humidity (DHT11 sensor)
*   hum_on        - turn on the humidifier
*   hum_off       - turn off the humidifier

###  Output variables
*    u        - humidity control input

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# PID_con
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code#pid_con) of the script.
### Input variables
   e             - control error in k period
   e_p1          - control error in k-1 period
   e_p2          - control error in k-2 period
   T_d           - derivative gain
   T_i           - integral gain
   T_s           - sampling period (in minutes)
   u_p1          - control input in k-1 period
   Z_r           - proportional gain

###  Output variables
   e_pN1         - update control error in k-1 period
   e_pN2         - update control error in k-2 period
   u             - control input in k period
   u_pN1         - update control input in k-1 period

###  Local variables
u_d           - control input difference
Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).


***
# Irrigation
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code#irrigation) of the script.
### Input variables
*   soil_hum      - soil humidity
*   soil_min      - minimum preferred soil humidity

### Output variables
*   u             - irrigator control input
Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# Light
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code#light) of the script.
### Input variables
*   light_int     - minimum preferred light intensity
*   light_off     - turn off the light
*   light_on      - turn on the light
*   light_val     - light intensity
*   t_h           - current time hour
*   time_down     - daytime control start
*   time_up       - night-time control start

### Output variables
*   u             - lighting control input

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# Terminator
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code#terminator) of the script.
### local variables
*   options       - settings to connect to the Arduino API Cloud.
Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).



***
# Email
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.1-Errors#email) of the script.
### Input variables
*    id            - identifier of the emerged error. Specifies the type of
                   e-mail to send about the corresponding error.

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

### Local variables
 data          - user e-mail credentials
*   destin        - recipient's e-mail address
*   email_times   - container of the latest sent e-mail times
*   fileID        - loaded file ID
*   keySet        - array of e-mail specifications
*   msg           - description of the detected error (e-mail message)
*   password      - sender's password
*   source        - sender's e-mail address
*   spec          - e-mail send attempts
*   subj          - name of the detected error (e-mail subject)
*   valueSet1     - array of e-mail titles
*   valueSet2     - array of e-mail bodies

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# Email2
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.1-Errors#email2) of the script.
### Input variables
* id            - identifier of the emerged e-mail

### Local variables
*   data          - user e-mail credentials
*   destin        - recipient's e-mail address
*   email_times   - container of latest sent e-mail times
*   fileID        - loaded file ID
*   keySet        - array of e-mail specifications
*   msg           - description of the detected anomaly (e-mail message)
*   password      - sender's password
*   source        - sender's e-mail address
*   spec          - e-mail send attempts
*   subj          - type of the detected anomaly (e-mail subject)
*   valueSet1     - array of e-mail titles
*   valueSet2     - array of e-mail bodies

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# Reconnect
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud#reconnect) of the script.
### Output variables
*   options       - settings to connect to the Arduino API Cloud

### Local variables
*   access_token  - Arduino API Cloud connection access token
*   client_id     - Arduino API Cloud ID
*   client_secret - Arduino API Cloud secret
*   data          - cloud connection credentials
*   headerFields  - cloud connection headerfields
*   id            - error identifier
*   response      - Arduino API Cloud response
*   spec          - e-mail send attempts
*   url           - server URL address

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# D_TYPE
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud#d_type) of the script.
### Input variables
* pid - identifier of the used device.
### Output variables
* PID - Arduino API Cloud pid identificator for the used device.
### Local variables
* type_d - types of the different used devices.
Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# Device
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud#device) of the script.
### Input variables
*  id            - identifier of the demanded device type

### Output variables
*    ID            - Arduino API Cloud ID identificator for the type the demanded device

### Local variables
*   device        - container of IDs of available device types
*   fileID        - loaded file ID
*   keySet        - ID specs
*   valueSet      - ID values

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# SEND_DATA
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud#send_data) of the script.
### Input variables
*    doorNN        - door opening position - neural network data
*   e_k1          - control error in k-1 period
*   e_k2          - control error in k-2 period
*   fan_S         - fan control input
*   hum_S         - humidity control input
*   irr_S         - irrigation control input
*   light_S       - lighting control input
*   temp_S        - temperature control input
*   u_k1          - control input in k-1 period

### Local variables
*   options       - settings to connect to the Arduino API Cloud.

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# WRITE_DATA
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud#wite_data) of the script.
### Input variables
*    pid           - identifier of the used device.

*    id            - identifier of the device type.

*    data          - control input data (structure type).

*    error_key     - identifier of the error that occurred.

*    options       - settings to connect to the Arduino API Cloud.

### Local variables
*    spec          - specifies to send an e-mail and display the error to
                   the Command Window.
Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# READ_DATA
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud#read_data) of the script.
### Input variables
*   error_key     - identifier of the error type
*   id            - identifier of the demanded device type
*   options       - settings to connect to the Arduino API Cloud
*   pid           - identifier of the demanded device

### Output variables
*   data_val      - loaded data value from Arduino API Cloud

### Local variables
*   data          - loaded data from Arduino API Cloud
*   spec          - e-mail send attempts

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# LOAD_DATA
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud#load_data) of the script.
### Output variables
*   door_val      - door opening position
*   e_k1          - control error in k-1 period
*   e_k2          - control error in k-2 period
*   fan_off       - turn off the fan
*   fan_on        - turn on the fan
*   fan_S         - fan control input
*   hierarchy     - login permission access
*   h_max         - maximum preferred humidity
*   h_min         - minimum preferred humidity
*   hum_bme       - humidity (BME680 sensor)
*   hum_dht       - humidity (DHT11 sensor)
*   hum_off       - turn off the humidifier
*   hum_on        - turn on the humidifier
*   hum_S         - humidity control input
*   hum_val       - mean humidity
*   irr_S         - irrigation control input
*   light_int     - minimum preferred light intensity
*   light_off     - turn off the light
*   light_on      - turn on the light
*   light_S       - lighting control input
*   light_val     - light intensity
*   plant_id      - plant ID
*   samp          - sampling period
*   soil_hum      - soil humidity
*   time_down     - daytime control start
*   time_up       - night-time control start
*   T_bot         - temperature (bottom of the greenhouse)
*   t_d           - derivative gain
*   temp_S        - temperature control input
*   t_i           - integral gain
*   t_max         - maximum preferred temperature
*   T_top         - temperature (top of the greenhouse)
*   t_val         - mean temperature
*   u_k1          - control input in k-1 period
*   vent_dur      - ventilation duration
*   vent_start    - ventilation period
*   w_day         - daytime temperature setpoint
*   w_night       - night-time temperature setpoint
*   z_r           - proportional gain

###  Local functions
*   options       - settings to connect to the Arduino API Cloud

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).


***
# Errors
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.1-Errors#errors) of the script.
###  Input variables
*   id            - error identifier
*   spec          - e-mail send attempts

### Output variables
*   options       - settings to connect to the Arduino API Cloud

### Local variables
*   eType         - type of the detected error (error specification)
*   eMessage      - description of the detected error (error message)
*   keySet        - array of error specifications
*   valueSet1     - array of error titles
*   valueSet2     - array of error bodies

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).


***
# Anomalies
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.1-Errors#anomalies) of the script.
### Input variables
*   count         - Vesna control iteration period
*   fan_off       - turn off the fan
*   fan_on        - turn on the fan
*   fan_S         - fan control input
*   HUM_avg       - humidity mean value
*   h_max         - maximum preferred humidity
*   h_min         - minimum preferred humidity
*   hum_off       - turn off the humidifier
*   hum_on        - turn on the humidifier
*   hum_S         - humidity control input
*   irr_S         - irrigation control input
*   light_int     - minimum preferred light intensity
*   light_off     - turn off the light
*   light_on      - turn on the light
*   light_S       - lighting control input
*   light_val     - light intensity
*   soil_hum      - soil humidity
*   soil_min      - minimum preferred soil humidity
*   T_avg         - temperature mean value
*   temp_S        - temperature control input
*   t_h           - current time hour
*   time_down     - daytime control start
*   time_up       - night-time control start
*   t_max         - maximum preferred temperature
*   vent_duration - ventilation duration
*   vent_start    - ventilation period

###  Output variables
*   options       - settings to connect to the Arduino API Cloud.

###  Local variables
*   eType         - type of the detected error (error specification).
*   eMessage      - description of the detected error (error message).

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).
***
# CREDENTIALS
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud#credentials) of the script.
### Output variables
* data          - Arduino API Cloud connection credentials (id & secret)

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).
***
# CREDENTIALS2
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud#credentials2) of the script.
### Output variables
* data          - send e-mail credentials (sender's & recipient's e-mails, sender's e-mail password)

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# NN_LOAD
Back to [description](https://github.com/oravec-juraj/vesna/wiki/3-SmartSensor-based-on-the-neural-network#nn_load) of the script.
### Output variables
*   pos           - door opening position - neural network data

### Local variables
*   bme_vals      - BME sensor humidity data set (of length 'samples')
*   bot_vals      - bottom greenhouse temperature data set (of length
                   'samples')
*   data_bme      - N-last humidity data from BME sensor
*   data_bot      - N-last bottom greenhouse temperature data
*   data_dht      - N-last humidity data from DHT sensor
*   data_top      - N-last top greenhouse temperature data
*   dht_vals      - DHT sensor humidity data set (of length 'samples')
*   inputs        - input data for Python neural network
*   options       - settings to connect to the Arduino API Cloud
*   samples       - the smallest necessary length of the time series of
                   data for detection
*   time_vals     - time data set (of length 'samples')
*   top_vals      - top greenhouse temperature data set (of length
                   'samples')

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).

***
# SMMR
Back to [description](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code#smmr) of the script.
### Input variables
*   door_val      - door opening position
*   fan_S         - fan control input
*   h_max         - maximum preferred humidity
*   h_min         - minimum preferred humidity
*   HUM_bme       - humidity (BME680 sensor)
*   HUM_dht       - humidity (DHT11 sensor)
*   hum_S         - humidity control input
*   id            - identifier of the emerged e-mail
*   irr_S         - irrigation control input
*   light_int     - minimum preferred light intensity
*   light_S       - lighting control input
*   light_val     - light intensity
*   samp          - sampling period
*   soil_hum      - soil humidity
*   t_d           - derivative gain
*   t_h           - current time hour
*   t_i           - integral gain
*   time_down     - daytime control start
*   time_up       - night-time control start
*   T_bot         - temperature (top of the greenhouse)
*   temp_S        - temperature control input
*   t_max         - maximum preferred temperature
*   T_top         - temperature (bottom of the greenhouse)
*   vent_dur      - ventilation duration
*   vent_start    - ventilation period
*   w_day         - daytime temperature setpoint
*   z_r           - proportional gain

### Output variables
*   id            - identifier of the emerged e-mail

### Local variables
*   data          - e-mail body text
*   data_C        - user e-mail credentials
*   destin        - recipient's e-mail address
*   fileID        - loaded file ID
*   msg           - description of the sent data (e-mail message)
*   password      - sender's password
*   source        - sender's e-mail address
*   spec          - e-mail send attempts
*   subj          - type of the send data (e-mail subject)

Back to [top](https://github.com/oravec-juraj/vesna/wiki/List-of-variables).