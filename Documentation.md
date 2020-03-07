This will be the main entry point to documentation, with table of contents and links to translations.

# Install

# What's a story pack made of?

Before you start making your own story packs, you may want to understand what it's made of, and what the Story Teller expects. Here is a brief introduction to the story pack structure.

> If you are just interested in making a (relatively simple) story pack, you can skip this part and go directly to the "simplified mode" chapter. Simplified nodes encapsulate the most common behaviors you may want to use, without needing a deep understanding of the structure of a story pack. I recommend you take a look at the example pack (which is already loaded when you open the editor).

To put it simply, a story pack is a tree of two types of nodes:
- Stage Nodes, which can play an audio file and/or display an image,
- Action Nodes, which can be seen as a "menu", or a list of Stage Nodes available to the user at one point.

The root of the tree is a Stage Node, it contains the images and audio that are played by the Story Teller when the user is choosing a story pack. You can see it as the "cover" of your pack.

To let the user interact with your story, you must define the behavior when OK and HOME buttons are pressed. This transition is handled by linking the button to an Action Node. The first "menu item" (a Stage Node) will be played (or you can choose to play another item). At this point, the Action Node now controls which items are available to the user through the scroll wheel: moving the wheel left or right will navigate through all the "menu items".

You can chain Stage Nodes and Action Nodes however you like, but keep in mind the "golden rule": **a Stage Node can only transition to an Action Node, and an Action Node contains a list of Stage Nodes only**.

You'll see that there are more subtleties, that you can control what the user can or cannot do at any point in your story pack, but I'll leave this for another part of the documentation.


# User Interface

## Main layout
## Library
## Editor

# Recommendations regarding media assets

