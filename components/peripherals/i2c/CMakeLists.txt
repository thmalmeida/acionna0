idf_component_register(SRCS i2c_driver.cpp
                       INCLUDE_DIRS include
                        REQUIRES helper esp_driver_gpio esp_driver_i2c)
                    #    REQUIRES helper driver)