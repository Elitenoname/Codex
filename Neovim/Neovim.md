# Neovim

## Overview
Looking to use neovim with hopefully a small set of plugin and config to work with config and possibly do programing. The goal with this is to learn and use Neovim.

## Config layout
The idea here is that we will have a main init.lua file that will then load each sub config. we have broken the layout down into two directories.
    
    1. core - This directory will hold the core configs for Neovim.
        - keymap.lua should only have key mappings for Neovim and no plugin mappings.
        - options.lua will contain the base options for neovim
    
    2. plugins - This directory will hold each plugin lua file that we are currently using inside of neovim. the goal here should be 1 file per plugin and this will take care of install through vim.pack and the config of the plugin

## Plugins

A list of the plugins i am currently using and why.

1. telescope - This is to find files and jump between them quickly.
2. treesitter - Adds adds linting and language support for different programming languages. 
3. cyberdream - this is the theme for neovim.
4. nvimtree - Adds a folder hierarchy. Not sure if i will be keeping this as telescope does the same thing in a way. 

## Notes

