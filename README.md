# About This Vault

This repository is a template of the Obsidian Vault that I set up and use. There's a lot to learn when starting with Obsidian (let alone someone else's custom setup) with no experience using it so I tried to document some helpful information in this README to help make that process easier.

## Using This Template

1. Clone this repo
2. Within Obsidian, select "Open folder as vault"
3. Turn off Community Plugin Restrictions when prompted
	- Or don't, and review the plugins first :)

## Documentation

- [Obsidian](https://obsidian.md/)
- [Tasks](https://publish.obsidian.md/tasks/Introduction)
- [Dataview](https://blacksmithgu.github.io/obsidian-dataview/)
- [Templater](https://silentvoid13.github.io/Templater/)

## Theme

The theme in use for this vault is Catppuccin (found under the Appearance tab in the Settings), but the settings for it can be edited within the Style Settings plugin (found under the Community Plugins section of the settings).

# Handy Shortcuts

## Quick Options

- Settings Shortcut: `ctrl+,`
- Command Palette: `ctrl+p`

## Searching

- Find File: `ctrl+o`
	- Pressing `enter` on a file will replace the current tab with the selected file
	- Pressing `ctrl+enter` on a file will open that file in a new tab
- Find word in current file: `ctrl+f`  
- Search through the vault (grepping): `ctrl+shift+f`
	- Can search for specific words, tags, properties, etc.  The search dialog will show a menu on those options

## Tasks

- Turn the current line into a task. After that, it will cycle between completing the task and undo the completion of the task: `ctrl+l`
- Open the create/edit task dialog box: `ctrl+shift+l`

# Vault Setup

There are a few things that I have set up on this Obsidian Vault that you can mess with. Here are some of the more notable ones:

## Tagging

You can include tags in a file's properties (type `---` at the top of a file to insert properties if it isn't already there), or inline within a file (ex: on a task). My philosophy on using tags here is that the highest level tags should be a meta level tag to help organize tags for myself and then the sub-tags are related to the content. Here's how the tags are set up for this vault:

- `note`: placed in a file property, it denotes the type of note a file is
- `task`: placed on the same line as a task (markdown for this is `- [ ] <task content>`). Not all tasks need them but sometimes I want to separate a type of task like research topics and source material I want to come back to whenever I have time. Take a look at the files in `Task Files/` and `Daily Notes` to see a few examples of the inline tasks.
- `topic`: Usually reserved for notes within `Brain Space` on the property level to categorize something for searching related notes in the Zettlekasten process
- `people`: Freely used anywhere that feels relevant. If I use it on a task, it's usually to attribute why I wrote the task. If it's on a file property, it's usually because I have a thought that I wanted to journal about and it's related to a specific person.

## Hotkeys

You can add/remove/change the keyboard shortcuts from the settings menu. I didn't mess with it too much for this plugin (pretty much just the create/edit task shortcut) but wanted to point this out so you can look through it and adjust as needed.

## Core vs Community Plugins

The plugin ecosystem is divided into the categories listed on the header. The Core Plugins are provided by the devs from the Obsidian app and the Community Plugins are any plugins that you can download and install from the internet. The important thing to note here is that most plugins have their own settings that you can mess with in the Settings menu.

## Templater

I have a few mappings set up so that, whenever you create a new note in a specific directory, the Templater plugin will automagically insert a template into the new note for you. You can see the mappings in the settings for the plugin itself. The templates live in `Asssets/Templates` and they're pretty simple. The most important thing for me is that they have the right properties I want (like note type).

The only caveat to this is that the Daily Notes are also set up with something like this but it's managed through the Daily Note core plugin itself.

# Directory Structure

## Assets

Space to put files that you generally don't need to access yourself, but are helpful in other contexts. Examples include:
- Images that get embedded in other files
- Support files for plugins (ex: Excalidraw plugin, if you install that) 
- Templates (for both the core plugin and the community plugin)

## Brain Space

Where journaling happens when you want to dive into topics. I personally (try) to use Zettlekasten to create linked notes but use it however you want. My personal needs include types of notes like the ones below:

### Documentation

To remember how I have one of my devices (laptop/phone/etc) set up and various shell commands I may need later. Or info on how I do particular things like finding and downloading insurance cards. This space is great for writing down instructions/facts that don't fit into diving into my own thoughts. It's not a part of the Zettlekasten process but helpful to me. The other types of notes here are definitely part of the process though

### Source Notes

Extracting information out of blog posts/books/videos/talks/etc. Basically these notes are a way to remember the important bits out of experiences you've had to expound on later.

### Thought Notes

These notes is where your own thinking happens. Whether it comes from random thoughts you have or when you want to add onto ideas from s a Source Note.

### Permanent Notes

In the official Zettlekasten process, this is where you take Source and Thought notes and move them here for longer term storage. And then you're supposed to somewhat cull the notes in the previous two sections but I don't really do this part. Up to you! 🤷🏻‍♀️

## Daily Notes

A great place to just write down notes and tasks as the day happens. This is usually where I put down information for things I want to come back to later. Also it's the most common spot for where I start a Zettlekasten process. It usually goes like this:

1. Write down a thought in a Daily Note
2. Extract what's important from the Daily Note and copy/rewrite it into a Brain Space note (usually Thoughts) and also link to it
3. Whenever I have time, expand on that thought or add other linked thoughts

This way I have a trace from when I had a thought in the Daily note to a set of other thoughts. You don't have to link it from a Daily Note but for some reason it makes sense to me.

## Projects

This is a great place to store things you need to do where you want to set aside focus time and not have the tasks within a project mix with other tasks so you can just focus on them. This is how it works:

- Each project has its own directory with the name of the project as the directory name
- Each task within a project has its own note. When you create a new note, the Templater plugin will

## Task Files

The files in this directory is basically a database of tasks that you'll interact with elsewhere. It's helpful for tracking recurring tasks that you want to track. I try to treat each file as if it's a database table and keep relevant tags on each task to be able to easily query later in a different location.

## Views

This is where I gather all of the important information into different types of dashboards for myself. This is where the querying features of the Tasks and Dataview plugins shine. It might be easiest to just take a look at the files I have in there to see how they work and tweak from there.

# Vault TODOS

## Kanban Board

One thing that I was not able to complete for this template vault is to add a project Kanban board feature. There are a few Community Plugins (e.g. [obsidian-kanban](https://github.com/mgmeyers/obsidian-kanban) and [obsidian-projects](https://github.com/marcusolsson/obsidian-projects)) available for this but I'm opting to wait for the Base plugin (a Core Plugin) to finish with their development cycle that will add it in the future.

Obsidian Roadmap Link: https://obsidian.md/roadmap/