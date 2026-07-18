# myprograms: 각 "서브폴더" = 그 안의 .cpp 전부를 링크한 프로그램 하나.
# (mytools는 파일당 1프로그램, 여기는 폴더당 1프로그램)
file(GLOB PROG_DIRS CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/*)

foreach(DIR ${PROG_DIRS})
    if(IS_DIRECTORY ${DIR})
        file(GLOB PROG_SRCS CONFIGURE_DEPENDS ${DIR}/*.cpp)
        if(PROG_SRCS)                                   # .cpp 있는 폴더만 프로그램으로
            get_filename_component(PROG_NAME ${DIR} NAME)

            add_executable(${PROG_NAME} ${PROG_SRCS})   # 폴더 안 .cpp 전부

            target_link_libraries(${PROG_NAME} PRIVATE mylibc)

            target_link_options(${PROG_NAME} PRIVATE
                -nostdlib
                -T ${CMAKE_CURRENT_SOURCE_DIR}/linker.ld
            )

            set_target_properties(${PROG_NAME} PROPERTIES
                LINK_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/linker.ld
                FOLDER "myprograms"
            )

            add_custom_command(TARGET ${PROG_NAME} POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E make_directory ${BOOT_OUT_DIR}
                COMMAND objcopy -O binary
                    --only-section=.text --only-section=.rodata --only-section=.data
                    $<TARGET_FILE:${PROG_NAME}>
                    ${BOOT_OUT_DIR}/${PROG_NAME}.o
                VERBATIM
            )

            list(APPEND PROG_TARGETS ${PROG_NAME})
        endif()
    endif()
endforeach()

# makeimg 가 의존할 수 있도록 집계
add_custom_target(programs_all DEPENDS ${PROG_TARGETS})
