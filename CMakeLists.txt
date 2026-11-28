cmake_minimum_required(VERSION 3.5)
project(CFS_SCH_LAB C)

# These references are specifically needed for the table build
# it is easiest to add them as directory properties so they won't
# be considered include directories for TO_LAB itself.  Each one
# gets a macro for conditional inclusion in the subscription table.
foreach(EXT_APP mxm_app huff_app to_con ci_lab to_lab sample_app sc hs hs_app lc ds fm)
  list (FIND TGTSYS_${SYSVAR}_APPS ${EXT_APP} HAVE_APP)
  if (HAVE_APP GREATER_EQUAL 0)
    include_directories($<TARGET_PROPERTY:${EXT_APP},INTERFACE_INCLUDE_DIRECTORIES>)
    string(TOUPPER "HAVE_${EXT_APP}" APP_MACRO)
    add_definitions(-D${APP_MACRO})
  endif()

  list (FIND TGTSYS_${SYSVAR}_STATICAPPS ${EXT_APP} HAVE_APP)
  if (HAVE_APP GREATER_EQUAL 0)
    include_directories($<TARGET_PROPERTY:${EXT_APP},INTERFACE_INCLUDE_DIRECTORIES>)
    string(TOUPPER "HAVE_${EXT_APP}" APP_MACRO)
    add_definitions(-D${APP_MACRO})
  endif()
endforeach()


set(SCH_LAB_SRCS fsw/src/sch_lab_app.c)

if(SCH_LAB_APP_USE_STATIC_TABLE)
  cfe_locate_implementation_file(SCH_LAB_TABLE_SRC "sch_lab_table.c"
    FALLBACK_FILE "${CMAKE_CURRENT_SOURCE_DIR}/fsw/tables/sch_lab_table.c"
    SUBDIR tables
  )
  list(APPEND SCH_LAB_SRCS ${SCH_LAB_TABLE_SRC})
  add_definitions(-DSCH_LAB_APP_USE_STATIC_TABLE=1)
endif()

# Create the app module
add_cfe_app(sch_lab ${SCH_LAB_SRCS})

if(NOT SCH_LAB_APP_USE_STATIC_TABLE)
  add_cfe_tables(sch_lab fsw/tables/sch_lab_table.c)
endif()

target_link_libraries(sch_lab tbl)
