SET(SOURCES screens/ui_MainScreen.c
    screens/ui_Info.c
    screens/ui_Setup.c
    screens/ui_LessCommonSetup.c
    screens/ui_WifiConfig.c
    screens/ui_MqttConfig.c
    screens/ui_MatterConfig.c
    screens/ui_DeviceName.c
    screens/ui_ThermostatRestart.c
    ui_theme_manager.cpp
    ui_themes.cpp
    ui.c
    components/ui_comp_hook.c
    ui_helpers.c
    ui_events.cpp
    images/ui_img_flame_png.c
    images/ui_img_snowflake_png.c
    images/ui_img_gear_png.c
    images/ui_img_sun_png.c
    fonts/ui_font_Inter12.c
    fonts/ui_font_Inter16.c
    fonts/ui_font_Inter22.c
    fonts/ui_font_Inter60.c
    fonts/ui_font_Inter80.c)

add_library(ui ${SOURCES})
