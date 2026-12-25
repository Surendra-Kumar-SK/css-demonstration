# CSS Entities Example

A clean HTML5 and CSS3 practice webpage demonstrating how to display special characters, icons, and symbols using CSS Unicode escape codes inside the `content` property.

## Overview
Unlike HTML entities (which use `&name;` or `&#number;`), CSS uses hexadecimal Unicode escape sequences (prefixed with a backslash `\`) inside the `content` property of `::before` and `::after` pseudo-elements to inject symbols and icons cleanly via stylesheets.

## CSS Entities Covered
| Symbol | Description | CSS Escape Code | CSS Usage Example |
| :--- | :--- | :--- | :--- |
| `✓` | Check Mark | `\2713` | `content: "\2713 ";` |
| `★` | Black Star | `\2605` | `content: "\2605 ";` |
| `♥` | Black Heart | `\2665` | `content: "\2665 ";` |
| `→` | Rightwards Arrow | `\2192` | `content: " \2192";` |
| `©` | Copyright Sign | `\00A9` | `content: "\00A9 ";` |
| `®` | Registered Sign | `\00AE` | `content: "\00AE";` |
| `™` | Trade Mark Sign | `\2122` | `content: "\2122";` |
| `€` | Euro Sign | `\20AC` | `content: "\20AC";` |
| `•` | Bullet Point | `\2022` | `content: "\2022 ";` |
| `«` / `»` | Double Angle Quotes | `\00AB` / `\00BB` | `content: "\00AB ";` |

## Technologies Used
* **HTML5**
* **CSS3** (`::before`, `::after`, and `content`)

# Preview
<img width="341" height="224" alt="image" src="https://github.com/user-attachments/assets/1c3678cd-478b-4418-8a8c-279b01f32ecb" />
