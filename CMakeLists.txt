cmake_minimum_required(VERSION 3.22)

project(geant4_wasm)

set (CMAKE_CXX_STANDARD 17)

file(GLOB sources ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cc)
file(GLOB headers ${CMAKE_CURRENT_SOURCE_DIR}/include/*.hh)

if (NOT EXPAT_INCLUDE_DIR)
        message( FATAL_ERROR "You must specify EXPAT_INCLUDE_DIR")
endif()

if (NOT EXPAT_LIBRARY)
        message( FATAL_ERROR "You must specify EXPAT_LIBRARY")
endif()

if (NOT XercesC_INCLUDE_DIR)
        message( FATAL_ERROR "You must specify XercesC_INCLUDE_DIR")
endif()

if (NOT XercesC_LIBRARY) 
        message( FATAL_ERROR "You must specify XercesC_LIBRARY")
endif()

if (EMSCRIPTEN)
        option(PACKAGE_DATASETS "Package Geant4 datasets" ON)
        option(EMIT_TSD "Emit TypeScript declarations" ON)

        if (NOT  Geant4_DIR)
                message( FATAL_ERROR "You must specify Geant4_DIR")
        endif()

        if (NOT PTL_DIR)
                message( FATAL_ERROR "You must specify PTL_DIR")
        endif()

        if (PACKAGE_DATASETS)
                if (NOT LAZY_GENERATOR)
                        message( FATAL_ERROR "You must specify LAZY_GENERATOR")
                endif()
        
                if (NOT DATASETS_SOURCE_DIR)
                        message( FATAL_ERROR "You must specify DATASETS_SOURCE_DIR")
                endif()
        
                if (NOT DATASETS_LIST)
                        message( FATAL_ERROR "You must specify DATASETS_LIST")
                endif()
        
                message()
        
                if (NOT EMSCRIPTEN_FILE_PACKAGER)
                        message( FATAL_ERROR "You must specify EMSCRIPTEN_FILE_PACKAGER")
                endif()
        endif()

        find_package(Geant4 REQUIRED ui_all)

        add_executable(geant4_wasm geant4.cpp geant4.hpp ${sources} ${headers})

        target_include_directories(geant4_wasm PRIVATE include)
        target_link_libraries(geant4_wasm PRIVATE ${Geant4_LIBRARIES})

        set_target_properties(geant4_wasm PROPERTIES LINK_FLAGS 
                        "-s WASM=1 \
                         -s MODULARIZE=1 \
                         -s EXPORT_ES6=1 \
                         -s EXPORT_NAME=createWasmModule \
                         -s INITIAL_MEMORY=64MB \
                         -s ALLOW_MEMORY_GROWTH=1 \
                         -s MAXIMUM_MEMORY=512MB \
                         -s ENVIRONMENT='worker' \
                         -s FORCE_FILESYSTEM  \
                         -s EXPORTED_RUNTIME_METHODS='[\"FS\", \"addFunction\"]' \
                         -s ALLOW_TABLE_GROWTH \
                         --use-preload-cache \
                         --pre-js ./setup_env.js \
                         -lembind")

        if (EMIT_TSD)
                target_link_options(geant4_wasm PRIVATE
                        --emit-tsd "geant4_wasm.d.ts"
                )
        endif()

        if (PACKAGE_DATASETS)
        set(DATASETS_TARGET_DIR "data")
        set(JS_TARGET_DIR "js")

        message(${EMSCRIPTEN_FILE_PACKAGER})

        find_package(Python REQUIRED)
        foreach(dataset ${DATASETS_LIST})
                set(DATASET_SOURCE_DIR "${DATASETS_SOURCE_DIR}/${dataset}")
                set(DATASET_MAP_DIR "${DATASETS_TARGET_DIR}/${dataset}")
                set(DATASET_TARGET "${DATASET_MAP_DIR}.data")
                set(JS_TARGET "${JS_TARGET_DIR}/preload_${dataset}.js")
                set(DATASET_FILE "${DATASET_SOURCE_DIR}@${DATASET_MAP_DIR}")

                message(${DATASET_SOURCE_DIR})
                message(${DATASET_MAP_DIR})
                
                add_custom_command(
                        TARGET geant4_wasm POST_BUILD
                        COMMAND ${CMAKE_COMMAND} -E make_directory ${PROJECT_BINARY_DIR}/${DATASETS_TARGET_DIR}
                        COMMAND ${CMAKE_COMMAND} -E make_directory ${PROJECT_BINARY_DIR}/${JS_TARGET_DIR}
                        COMMAND ${Python_EXECUTABLE} ${EMSCRIPTEN_FILE_PACKAGER} ${PROJECT_BINARY_DIR}/${DATASET_TARGET}
                                                        --preload ${DATASET_FILE}
                                                        --js-output="${PROJECT_BINARY_DIR}/${JS_TARGET}" 
                                                        --quiet 
                                                        --use-preload-cache
                                                        --export-es6
                                                        --no-node
                                                        --separate-metadata
                        COMMENT "Packaging dataset ${dataset} for Emscripten"
                )
        endforeach(dataset ${DATASETS_LIST})

        find_package(Python REQUIRED)
        foreach(dataset ${DATASETS_LIST})
                set(DATASET_SOURCE_DIR "${DATASETS_SOURCE_DIR}/${dataset}")
                add_custom_command(
                        TARGET geant4_wasm POST_BUILD
                        COMMAND ${Python_EXECUTABLE} ${LAZY_GENERATOR} 
                                --input "${DATASET_SOURCE_DIR}"
                                --url "https://s3p.cloud.cyfronet.pl/geant4-wasm/datasets/${dataset}"
                                --output "${PROJECT_BINARY_DIR}/lazy_files/load_${dataset}.json"
                                --vpath "/data/${dataset}"
                        COMMENT "Packaging dataset ${dataset} for Emscripten"
                )
        endforeach(dataset ${DATASETS_LIST})
        endif()
else()
        find_package(Geant4 PATHS "/workspaces/cpp/geant4/install" REQUIRED ui_all)

	add_library(geant4_wasm geant4.cpp ${sources} ${headers})

        target_include_directories(geant4_wasm PRIVATE include)
        target_include_directories(geant4_wasm PUBLIC .)
        target_link_libraries(geant4_wasm PRIVATE ${Geant4_LIBRARIES})
endif()

file(GLOB SCRIPTS ${PROJECT_SOURCE_DIR}/scripts/*)

foreach(_script ${SCRIPTS})
        get_filename_component(_script ${_script} NAME)
        configure_file(
        ${PROJECT_SOURCE_DIR}/scripts/${_script}
        ${PROJECT_BINARY_DIR}/${_script}
        COPYONLY
        )
endforeach()