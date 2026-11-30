# build debug as default
BUILD ?= debug

ifeq ($(filter $(BUILD),debug release),)
    $(error Invalid BUILD '$(BUILD)' - must be 'debug' or 'release')
endif

CC      ?= gcc
MKDIR   := mkdir -p
RM      := rm -rf

REQUIRED_TOOLS := $(CC)

# add .exe extension on windows
EXE_EXT := $(if $(filter Windows_NT,$(OS)),.exe,)
TARGET  := mochee$(EXE_EXT)

PROFILE_DIR := $(abspath profile_data)
ifeq ($(OS),Windows_NT)
PROFILE_PREFIX := $(shell cygpath -w "$(CURDIR)")
else
PROFILE_PREFIX := $(CURDIR)
endif

INCLUDES := -Itinycthread
WFLAGS   := -Wall -Wextra -Wunused
LIBS     := -lm

SOURCES := $(wildcard *.c) $(wildcard tinycthread/*.c)

CFLAGS := -fdiagnostics-color=always

ifeq ($(BUILD),release)
    CFLAGS += -march=native -flto -O3 -DNDEBUG
else
    CFLAGS += -g -O0
endif

.PHONY: all debug release clean help profile_dir check_tools

all: check_tools profile_dir $(TARGET)

debug:
	@$(MAKE) BUILD=debug all

release:
	@$(MAKE) BUILD=release all

help:
	@printf '%s\n' \
	    'Available targets:' \
	    '  all (default)  Build the debug version' \
	    '  debug          Build the debug version' \
	    '  release        Build the optimized version with PGO and LTO' \
	    '  clean          Remove the executable and profile data' \
	    '  help           Show this help'

# check prerequisites first
check_tools:
	@for tool in $(REQUIRED_TOOLS); do \
		command -v $$tool >/dev/null 2>&1 || { \
			echo "Error: required tool '$$tool' not found on PATH."; \
			exit 1; \
		}; \
	done

profile_dir:
	@$(MKDIR) "$(PROFILE_DIR)"

# release = two-pass PGO build: compile with instrumentation, run a bench to gather profile data, then recompile using that data
ifeq ($(BUILD),release)
$(TARGET): $(SOURCES) Makefile
	$(RM) "$(PROFILE_DIR)"
	$(MKDIR) "$(PROFILE_DIR)"
	$(CC) $(CFLAGS) -fprofile-generate \
	    -fprofile-dir="$(PROFILE_DIR)" \
	    -fprofile-prefix-path="$(PROFILE_PREFIX)" \
	    $(WFLAGS) $(INCLUDES) $(SOURCES) -o $(TARGET) $(LIBS)
	cd .. && ./src/mochee$(EXE_EXT) bench
	$(CC) $(CFLAGS) -fprofile-use -fprofile-correction \
	    -fprofile-dir="$(PROFILE_DIR)" \
	    -fprofile-prefix-path="$(PROFILE_PREFIX)" \
	    $(WFLAGS) $(INCLUDES) $(SOURCES) -o $(TARGET) $(LIBS)
else
$(TARGET): $(SOURCES) Makefile
	$(CC) $(CFLAGS) $(WFLAGS) $(INCLUDES) $(SOURCES) -o $(TARGET) $(LIBS)
endif

clean:
	@$(RM) "$(TARGET)" "$(PROFILE_DIR)"