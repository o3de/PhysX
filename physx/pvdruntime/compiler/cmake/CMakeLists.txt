## SPDX-FileCopyrightText: Copyright (c) 2008-2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
## SPDX-License-Identifier: Apache-2.0

cmake_minimum_required(VERSION 3.21)

project(PVDRuntime C CXX)

INCLUDE(NvidiaBuildOptions)

# Match the SDK's build configurations and MSVC runtime definitions.
FOREACH(config DEBUG CHECKED PROFILE RELEASE)
	SET(CMAKE_CXX_FLAGS_${config} "${PHYSX_CXX_FLAGS_${config}}")
ENDFOREACH()
IF(MSVC)
	SET(CMAKE_CXX_FLAGS "${PHYSX_CXX_FLAGS}")
ENDIF()

INCLUDE(PVDRuntime.cmake)
SET_PROPERTY(TARGET PVDRuntime PROPERTY FOLDER "PVDRuntime")

IF(PX_GENERATE_SOURCE_DISTRO)
	FOREACH(FILE_NAME ${SOURCE_DISTRO_FILE_LIST})
		FILE(APPEND "${CMAKE_CURRENT_BINARY_DIR}/source_distro_list.txt" "${FILE_NAME}\n")
	ENDFOREACH()
ENDIF()

