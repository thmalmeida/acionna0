idf_component_register(SRCS timer_driver.cpp
                       INCLUDE_DIRS include                       # Edit following two lines to set component requirements (see docs)
                       REQUIRES esp_driver_gptimer)

