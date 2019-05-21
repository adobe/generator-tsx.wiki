# Introduction

This document serves to outline the general design principles upon which we have based the TSX generator. While it is by no means exhaustive, it aims to summarize the rules by which we've made many of the decisions that have shaped the [generator](https://yeoman.io/authoring/). Some of these rules are subjective, and at times are at odds with each other; reaching the right balance and making the right exceptions is the essence of how successful applications are designed.

## Goals

1. All source code files are written in TypeScript.
1. Easily create a new TypeScript/React project.
1. Easily create new project files that adhere to paradigms already in place.
1. Architectural decisions already made and implemented, but not set in stone!
1. Promote good testing practices.
1. Consistent coding standards via configuration and linting.
1. Improve the developer experience as much as possible.

## Non-goals

1. Anything that would require ejecting from the [CRA](https://facebook.github.io/create-react-app/).
1. Adding any specific branding or business logic. Let's keep it generic!
