# Overview

## Problem

With an increasing bar-going population, bartenders face the problem of spending time pouring the drink. We wanted to ease their work while ensuring that they can focus on customer satisfaction.

## Solution

We're programming the robot to be a bar tender that can dispense beer from a tap, allowing bartenders more freedom to interact with customers and keep them happy.

# Implementation Details

## Frontend

The frontend applies a Mobile First approach that adheres to Material by Google design principles. This optimizes usability by simplifying the ordering process to just two clicks: select a drink and select a size.

## Perception

Perception helps the robot identify the cups on the table allowing it grab the cup. The algorithm segments the surface using RANSAC and identifies objects above the surface. The robot then recognizes the surface as the table and uses thresholds to group objects above the table as cups.

## Motion and Navigation

Motion planning determines the behavior of the arm. It uses perception to locate the cups and fiducial markers to interact with the dispenser. These arm poses are programmed by demonstration. Navigation determines the robots base movement, allowing it to move between designated areas.  