Introduction
=============
Babbler is a little Twitter client, but despite its size, it needs good** system design!

_** Or at least what I think is good..._

Components
===========
There are quite a few components relating to system design. In no particular order:
  * Overall System Design
  * PC Software Design
    * Arduino <-> PC Linking (Communication) Design
  * Arduino Firmware Design
  * Arduino Hardware Design
  * TI-8x Software Design
    * TI-8x Software Source Architecture
    * TI-8x <-> Arduino Linking (Communication) Design

This page will obviously be dedicated towards discussing the overall system design.

Goals (for System Design)
=========================
The goals:
  * **Build something that doesn't need to be changed, ever.**  
    (It can be built upon, but the structure shouldn't change!)  
    Imagine building a house - you want to make sure that the foundation is solid so that there's no need to uproot it anytime in the future. (Basically, if you're uprooting the foundation, it should be an entirely new project.) The most important thing is extensibility - we want to be able to build on the system in the future without redesigning anything!
  * **KISS (Keep It Simple, Stupid), but don't make it a one trick pony.**  
    By far, a simpler system is a better system. However, if the system is designed to do only one thing (or very few things), there won't be any room for expansion in the future. Back to the house analogy - build a house, and only a house, but leave room for customization and furniture.
  * **Make it efficient, yet reliable.**  
    Running code on an Arduino and a TI-8x means that you don't get the super speediness of a speedy PC processor. However, it doesn't mean that shortcuts (and assumptions) should be made, either. This applies to everything - code and hardware should be efficient, but it should have some redundancies to make it reliable. House analogy: don't assume Aunt Sally knows how to climb the stairs - build a guardrail to make sure she doesn't fall!
  * **Fulfill the goal!**
    Despite all of these pretty words, it's important to remember this - don't lose sight of the goal! Using the house analogy (sorry!), what if we took everything above too seriously? We'd have a house that has skyscraper supports, earthquake bearings, extra rooms, a dedicated stairwell... yikes! This can certainly happen with software/hardware projects, too! At the end of the day, the project must fulfill its goal, and no more. Along the way, the project will have to add things to fulfill the goal - but only if it fulfills it! And while dependencies are being added, future extensibility can be considered while designing them, within reason.  
      
    **In short, here's a new acronym:** FOGS - Fulfill Original Goals, Stupid!

