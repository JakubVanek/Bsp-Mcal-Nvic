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
    Nvic_Types.h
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

# Directory for public headers (build interface)
set(PUBLIC_HEADERS_DIR ${CMAKE_CURRENT_BINARY_DIR}/PublicHeaders)

file(MAKE_DIRECTORY ${PUBLIC_HEADERS_DIR})

# Process all public headers
foreach(PublicHeader IN LISTS Nvic_PublicHeaders)
    
    # Copy (or configure) only the public header there
    configure_file(
        ${CMAKE_CURRENT_SOURCE_DIR}/${PublicHeader} 
        ${PUBLIC_HEADERS_DIR}/${PublicHeader}
        COPYONLY
    )
    
endforeach()


# Include necessary libraries
target_link_libraries( Nvic_Lib 
    PRIVATE 
        ${Nvic_DependentLibs}
)


target_include_directories( Nvic_Lib 
    PUBLIC
        $<BUILD_INTERFACE:${PUBLIC_HEADERS_DIR}>
        $<INSTALL_INTERFACE:include>
    PRIVATE
        ${Nvic_IncludeDirs}
)


message(STATUS "Nvic_Lib library created")

#========================= Documentation configuration ========================#
if(DOXYGEN_AVAILABLE STREQUAL "ON")
    Doxygen_AddPath("${CMAKE_CURRENT_SOURCE_DIR}/")
endif()
