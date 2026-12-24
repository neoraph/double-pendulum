cmake_minimum_required(VERSION 3.20)
project(DoublePendulum)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Détection automatique du mode Emscripten (Web) ou Natif
if(EMSCRIPTEN)
    message(STATUS "Mode de compilation : WebAssembly (Emscripten)")
    
    # Cible WebAssembly
    add_executable(pendulum_web src/main.cpp) # Mis à jour avec ton dossier src/
    
    # Options de COMPILATION indispensables pour qu'il trouve <SDL3/SDL.h>
    target_compile_options(pendulum_web PRIVATE "-O3" "-sUSE_SDL=3")
    
    # Options de LINKAGE spécifiques à Emscripten
    target_link_options(pendulum_web PRIVATE 
        "-O3"
        "-sUSE_SDL=3"
        "-sWASM=1"
        "--shell-file=${CMAKE_CURRENT_SOURCE_DIR}/template/template.html"
    )
    
    # Renommer la sortie en index.html pour le serveur web
    set_target_properties(pendulum_web PROPERTIES OUTPUT_NAME "index")
    set_target_properties(pendulum_web PROPERTIES SUFFIX ".html")
    
else()
    message(STATUS "Mode de compilation : Application Native")

    # Cible native PC
    add_executable(pendulum_native src/main.cpp)

    # Cherche SDL3 installé sur le système ; si absent, le télécharge et le compile via FetchContent
    find_package(SDL3 QUIET)
    if(NOT SDL3_FOUND)
        message(STATUS "SDL3 non trouvé sur le système → téléchargement via FetchContent")
        include(FetchContent)
        FetchContent_Declare(
            SDL3
            URL https://github.com/libsdl-org/SDL/releases/download/release-3.2.14/SDL3-3.2.14.tar.gz
            URL_HASH SHA256=b7e7dc05011b88c69170fe18935487b2559276955e49113f8c1b6b72c9b79c1f
        )
        set(SDL_SHARED OFF CACHE BOOL "" FORCE)
        set(SDL_STATIC ON  CACHE BOOL "" FORCE)
        set(SDL_TEST   OFF CACHE BOOL "" FORCE)
        FetchContent_MakeAvailable(SDL3)
    endif()

    target_link_libraries(pendulum_native PRIVATE SDL3::SDL3)
endif()
