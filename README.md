# PDA Stack Simulator - Balanced Parentheses Checker

A visual and interactive PDA (Pushdown Automaton) Stack Simulator for checking balanced parentheses with real-time step-by-step execution.

## Overview

This project is an educational tool that simulates a Pushdown Automaton to validate whether a string contains balanced/matched parentheses. It provides a visual representation of the stack operations and step-by-step execution trace, making it an excellent resource for learning formal language theory and automata.

## Features

- **Real-time Simulation**: Watch the stack operations as the PDA processes each character
- **Step-by-Step Execution**: Move through the algorithm step by step or run automatically
- **Visual Stack Representation**: See the stack state update in real-time
- **Input Validation**: Check if parentheses are balanced in your input
- **Responsive UI**: Glassmorphic design with smooth animations
- **Execution Trace**: Review the complete execution history and state changes

## How It Works

### Pushdown Automaton Logic

The simulator uses a PDA with the following rules:
- **Push**: When encountering an opening bracket `(`, push it onto the stack
- **Pop**: When encountering a closing bracket `)`, pop from the stack
- **Accept**: If the input is fully processed and the stack is empty, the string is balanced
- **Reject**: If a closing bracket is encountered with an empty stack, the string is not balanced

### User Interface

- **Left Panel**: Input controls and simulation speed settings
- **Center Panel**: Main visualization area showing the PDA state and stack contents
- **Right Panel**: Execution trace and step-by-step details

## Getting Started

### Installation

Simply open `index.html` in a modern web browser.

### Usage

1. Enter a string containing parentheses in the input field
2. Click "Start Simulation" or press Enter
3. Use the step buttons to advance through the algorithm or watch it run automatically
4. Observe the stack changes and execution trace

## Supported Input

The simulator accepts:
- Opening parentheses: `(`
- Closing parentheses: `)`
- Mixed strings with parentheses

Example valid inputs:
- `()` - Simple pair
- `(())` - Nested parentheses
- `()(())` - Multiple groups
- `()()()` - Sequential pairs

Example invalid inputs:
- `(` - Missing closing bracket
- `)` - Missing opening bracket
- `)(` - Incorrect order
- `((())` - Mismatched count

## Technical Stack

- **HTML5**: Structure and markup
- **CSS3**: Styling with glassmorphic effects and animations
- **Vanilla JavaScript**: PDA simulation logic and interactivity

## Browser Compatibility

Works with all modern browsers that support:
- ES6+ JavaScript
- CSS Grid and Flexbox
- CSS Backdrop Filters

## Educational Value

This tool is useful for:
- Understanding Pushdown Automata
- Learning formal language theory
- Visualizing stack-based algorithms
- Understanding context-free languages
- Computer Science education

## License

This project is for educational purposes.
