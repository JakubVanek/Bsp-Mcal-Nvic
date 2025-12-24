# Include current directory for provide headers include
set( Nvic_IncludeDirs
    ${CMAKE_CURRENT_SOURCE_DIR} 
)


# Set source files for library generation
# All used function files shall be added here.
set( Nvic_LibSrcs
    Nvic.c )


# Set public header files for the library
# All header files used by other libraries shall be added here.
set( Nvic_PublicHeaders 
    Nvic_Port.h 
)


# Set dependent libraries
# All libraries used by current target shall be added here.
set( Nvic_DependentLibs
    StartUp_Lib
    Ral_Lib
)


# Create library
add_library(Nvic_Lib STATIC ${Nvic_LibSrcs})


# Specify the public headers for the library
set_target_properties( Nvic_Lib PROPERTIES PUBLIC_HEADER "${Nvic_PublicHeaders}" )


# Include necessary libraries
target_link_libraries( Nvic_Lib 
    PRIVATE 
    ${Nvic_DependentLibs}
)


target_include_directories( Nvic_Lib 
    INTERFACE 
    ${Nvic_IncludeDirs}
)


message(STATUS "Nvic_Lib library created")

#========================= Documentation configuration ========================#
if(DOXYGEN_AVAILABLE STREQUAL "ON")
    Doxygen_AddPath("${CMAKE_CURRENT_SOURCE_DIR}/")
endif()
