# Exercise 3: Hello World and Markdown

## Overview

In this exercise, you will create a structured Markdown document containing student information, lists, links, an image, a table, a task list, a blockquote and Hello World code examples.

## Learning Objectives

By the end of this exercise, you should be able to:

- create a Markdown file;
- use headings, paragraphs and text emphasis;
- create ordered and unordered lists;
- insert links and local images;
- create tables and task lists;
- use blockquotes, inline code and fenced code blocks; and
- preview Markdown correctly on GitHub.

## Instructions

### Part A — Create the Markdown File

1. Open your `scst1133-exercises` repository.
2. Select **Add file → Create new file**.
3. Enter:

```text
exercise-03/hello-world.md
```

4. Add the Markdown content provided below.
5. Replace the placeholder information with your details.
6. Preview the document before committing it.

### Part B — Add a Local Image

1. Create this folder:

```text
exercise-03/images/
```

2. Upload a suitable image as:

```text
profile.png
```

3. Confirm that the image appears in `hello-world.md`.

## Required Markdown Content

````markdown
# Hello World

## Student Information

| Item | Details |
|---|---|
| Name | MOHAMAD SIRAJUDDIN HUSSIEN BIN ALMINRAZ |
| Matric Number | A26CS0447 |
| Section | SECTION 02 |
| GitHub Username | sirajuddinhussien |

## About This Exercise

This exercise introduces basic Markdown formatting and simple programming examples.

## Text Formatting

This is **bold text**.

This is *italic text*.

This is an example of `inline code`.

## Unordered List

- GitHub
- Markdown
- Python
- Java

## Ordered List

1. Create the file.
2. Add Markdown content.
3. Preview the document.
4. Commit the changes.

## My Learning Checklist

- [x] Create a Markdown file
- [x] Add headings and lists
- [x] Add a table
- [x] Add a link
- [x] Add an image
- [x] Add code blocks
- [ ] Improve the document

## Useful Links

- [SCST1133 course website](https://drshahizan.github.io/scst1133/)
- [SCST1133 GitHub repository](https://github.com/drshahizan/scst1133)

## Local Image

![Student profile or exercise evidence](images/profile.png)

## Hello World in Python

```python
print("Hello, World!")
```

## Hello World in Java

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

## Blockquote

> Clear documentation helps other people understand your work.

## Reflection

I learned how Markdown can be used to create structured technical documentation on GitHub.
````

## Required Repository Structure

```text
scst1133-exercises/
├── README.md
├── exercise-02/
│   ├── about-me.txt
│   └── github-repository.png
└── exercise-03/
    ├── hello-world.md
    └── images/
        └── profile.png
```

## Evidence Required

Your `hello-world.md` must include:

- at least one main heading and two subheadings;
- bold and italic text;
- one ordered list and one unordered list;
- one table;
- two working links;
- one local image;
- one task list;
- one blockquote;
- one inline-code example;
- Python and Java code blocks; and
- a short reflection.

## Reflection Questions

1. What is Markdown?
- basically a file that may be used to include many elements like code blocks, informations etc in the same file.
2. Why is Markdown widely used on GitHub?
- its simple and easy to use
3. What is the difference between inline code and a code block?
- difference in syntax, inline code collapses into a single line while code block preserves multiple lines
4. Why should images use meaningful alternative text?
- for accessibility and for fallback in case the image is broken, readers may still understand the context
5. How can Markdown improve project documentation?
- its clear, structured and friendly. easy to use because its a p

## Completion Checklist

- [x] I created `exercise-03/hello-world.md`.
- [x] I used all required Markdown elements.
- [x] I uploaded a local image.
- [x] I checked that the image and links work.
- [x] I previewed the document before committing.
- [x] I included a reflection.
