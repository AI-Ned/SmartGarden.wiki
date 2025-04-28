### ReadSensor Class:

- Read each sensor independently  `ReadSensors.read_sensor(sensor, do_write:bool)`   sensor paramater represents which sensor to read e.g `ReadSensors.read_sensor("temprature", 0)`.  

- Read all sensors `ReadSensors.read_all(do_write:bool)` do_write is a boolean field that will inform whether to write to the database or not. 1 = write, 0 = do not write

  