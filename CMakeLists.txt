# =====================================================================
# SEMESTRÁLNÍ PRÁCE PIA 1
# Rozpoznávání erytrocytů v průřezu cévy pomocí OpenCV
#
# Sestavení a spuštění:
#   cmake -S . -B build
#   cmake --build build
#   cmake --build build --target run
# =====================================================================

# Minimální požadovaná verze CMake
cmake_minimum_required(VERSION 3.16)

# Název projektu (C++)
project(semestralni_prace LANGUAGES CXX)

# Standard C++17 (kvůli std::filesystem)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Najít OpenCV (povinné) — jen potřebné moduly
# (bez opencv_viz, který by na Archu vyžadoval VTK a zbytečně failoval link)
find_package(OpenCV REQUIRED COMPONENTS core imgproc imgcodecs highgui)

# Spustitelný soubor z hlavního programu + hlavičky
add_executable(semestralni_prace
    main.cpp
    Parametry.h
)

# Napojení OpenCV (importované cíle)
target_include_directories(semestralni_prace PRIVATE ${OpenCV_INCLUDE_DIRS})
target_link_libraries(semestralni_prace PRIVATE
    opencv_core
    opencv_imgproc
    opencv_imgcodecs
    opencv_highgui
)

# Cíl "run" — sestaví a spustí program na vzorku (výstupy jdou do vystup/)
add_custom_target(run
    COMMAND semestralni_prace vzorek.jpg
    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
    DEPENDS semestralni_prace
    COMMENT "Spouštím semestralni_prace vzorek.jpg"
)
