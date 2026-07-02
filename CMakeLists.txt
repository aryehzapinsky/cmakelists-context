cmake_minimum_required(VERSION 4.0)

set(CMAKE_CXX_COMPILER /usr/bin/g++)

project(Context)

set(CONTEXT_DIRECTORY context_from_scratch)
add_custom_target(MakeFolder
    ${CMAKE_COMMAND} -E make_directory ${CONTEXT_DIRECTORY}
)

add_custom_target(GetContext
    COMMAND wget https://lmtx.pragma-ade.com/install-lmtx/context-linux-aarch64.zip
    COMMAND unzip context-linux-aarch64.zip 
    COMMAND chmod +x install.sh
    COMMAND sh install.sh
    WORKING_DIRECTORY ${CONTEXT_DIRECTORY}
    COMMENT "Get and install context."
    DEPENDS MakeFolder
)

add_custom_target(UpdateContext
    COMMAND sh install.sh
    WORKING_DIRECTORY ${CONTEXT_DIRECTORY}
    COMMENT "Update context by calling install script again."
    DEPENDS MakeFolder
)

cmake_path(CONVERT ${CONTEXT_DIRECTORY} TO_CMAKE_PATH_LIST CONTEXT_DIRECTORY_PATH)
cmake_path(APPEND CONTEXT_DIRECTORY_PATH tex/texmf-linux-aarch64/bin 
            OUTPUT_VARIABLE CONTEXT_BIN_PATH)
cmake_path(APPEND CONTEXT_BIN_PATH mtxrun
            OUTPUT_VARIABLE MTXRUN_COMMAND)
cmake_path(APPEND CONTEXT_BIN_PATH context
            OUTPUT_VARIABLE CONTEXT_COMMAND)

add_custom_target(RegenerateScripts
    COMMAND ${MTXRUN_COMMAND} --script cache --erase
    COMMAND ${MTXRUN_COMMAND} --generate
    COMMAND ${MTXRUN_COMMAND} --script font --reload --force
    COMMENT "Clear cache and regenerate fonts."
)

add_custom_target(ListAllFonts
    COMMAND ${MTXRUN_COMMAND} --script font --list --all
    COMMENT "List all fonts for mtxrun."
)
add_custom_target(ListAllFiragoFont
    COMMAND ${MTXRUN_COMMAND} --script font --list --all firago
    COMMENT "List all fonts for mtxrun." 
)
#could include --info here
add_custom_target(ListAllHelp
    COMMAND ${MTXRUN_COMMAND} --script font --names --convert FiraGo-Medium.otf
    COMMENT "List all fonts for mtxrun."
)
# Attempt to make cmake target for copying font files to the right place


cmake_path(APPEND CONTEXT_DIRECTORY_PATH tex/texmf-project 
            OUTPUT_VARIABLE CONTEXT_PROJECT)
# /workspaces/context_lmtx/context_2/context_from_scratch/tex/texmf-linux-aarch64/bin/context
# a little off here with absolute path, need to be in build_from_cmake - maybe
#  need to straighten out where these commands are being executed from...
cmake_path(ABSOLUTE_PATH CONTEXT_COMMAND BASE_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/build_from_cmake OUTPUT_VARIABLE ABSOLUTE_CONTEXT_COMMAND)
add_custom_target(BuildContent
    COMMAND ${ABSOLUTE_CONTEXT_COMMAND} bentcher.tex
    WORKING_DIRECTORY ${CONTEXT_PROJECT}
    COMMENT "Build Context document. ABSOLUTE_CONTEXT_COMMAND = ${ABSOLUTE_CONTEXT_COMMAND}"
)

add_custom_target(BuildFailingExample
    COMMAND ${ABSOLUTE_CONTEXT_COMMAND} second_paragraph_not_aligned_right_to_left
    WORKING_DIRECTORY ${CONTEXT_PROJECT}
    COMMENT "Build Context document that's the failing example."
)
add_custom_target(BuildFailingExampleVowels
    COMMAND ${ABSOLUTE_CONTEXT_COMMAND} vowel_placement_and_letter_positioning
    WORKING_DIRECTORY ${CONTEXT_PROJECT}
    COMMENT "Build Context document that's the failing example."
)

add_custom_target(MakeContext
    COMMAND ${ABSOLUTE_CONTEXT_COMMAND} --make
    COMMAND ${MTXRUN_COMMAND} --script context
    COMMENT "Make context after updating lmt files. ABSOLUTE_CONTEXT_COMMAND = ${ABSOLUTE_CONTEXT_COMMAND} \nMTXRUN_COMMAND = ${MTXRUN_COMMAND}"
)

# add_custom_target(
#     COMMAND 
# )
# Name [ALL] [command1 [args1...]] [COMMAND command2 [args2...] ...] [DEPENDS depend depend depend ... ] [BYPRODUCTS [files...]] [WORKING_DIRECTORY dir] [COMMENT comment] [JOB_POOL job_pool] [JOB_SERVER_AWARE <bool>] [VERBATIM] [USES_TERMINAL] [COMMAND_EXPAND_LISTS] [SOURCES src1 [src2...]]