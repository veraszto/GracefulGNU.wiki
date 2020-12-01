<img src="images/vim.logo.png" alt="" height="200" /> 

# DanVim is a Vim framework,

a proposed way of using Vim, with the intent to make Vim usage better and faster.

### This document is on ongoing building, it is under construction

### Introduction

#### Basic overview


Each project is encouraged to be opened in a different Tab\*1,
and each type of files(files=Buffers), for instance, 
java buffers, should be opened in the same window(Viewport/window), 
when having more than one files' types, which is almost always the case, then they are arranged horizontally, 
files of the same type are suggested to be at the same viewport

Custom menus are used to access buffers, recently opened buffers, and marks.

Popup overlays are put to the top right corner, saving keypresses to navigate to recent jumps.

Many options are set, and custom shortcuts are used extensively.

At DanVim, there is this concept of workspaces which are special kind of files 
used as a source for openning buffers and once opened easily returned to.

Status line and tab line have been customized.

\<SID\> has been used at all functions to address a possible lack of encapsulation.

An automatic and rapid mark system has been put as a new layer over the current Vim's marks mechanism.

It is aimed to a GNU/Linux system, to terminal Vims only with TERM=xterm-256color

#### DanVim Architecture

At your home you may already have a .vim folder, if not link it to the vim folder, otherwise merge it with yours.

...

#### 




1. Whenever tabs are referred to, they never mean terminal-emulator tabs, VimTabs instead.
