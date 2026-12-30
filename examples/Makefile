# How I keep `make` in a project that runs on mise: for people and tools that type `make` out of habit.
# Tasks live only in mise.toml, a new one works here at once. Needs no more than make 3.81, the one on a Mac.
#
#   make            list of the tasks
#   make check      the same as `mise run check`
#   make lint:go    a colon in the name is fine
#
# Arguments for a task do not fit through make: `mise run test -- -v`.

.DEFAULT_GOAL := help

.PHONY: help FORCE
help:
	@mise tasks ls

# Every other name goes to mise. FORCE: a folder called `build` or `test` must not count as "up to date".
%: FORCE
	@mise run '$@'

# make tries to rebuild its own file first; without this line it would ask mise for a task called "Makefile".
Makefile: ;
