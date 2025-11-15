idf_component_register(SRCS "detector-bluetooth.c"
                       INCLUDE_DIRS "."
                       REQUIRES bt nvs_flash freertos)
