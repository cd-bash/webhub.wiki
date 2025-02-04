[<- Back to viewws](https://github.com/cd-bash/webhub/wiki/Views)

The building blocks of any page’s template are the view’s utilities. When rendering content from a view function, these utilities are loaded to assemble and organize the given content. This approach centralizes rendering content in a single location, making it more flexible to modify as needed. 

When text, images, titles and other content are rendered, they come through a utility function. No DOM content should be injected directly from a view function. This prevents conflicts between different APIs.

## Text Utilities

### Write Titles

This procedure inserts a heading, or title, into a layout’s structure. It takes two parameters: the importance of the title, which should be a form of headline (h1, h2, h3, etc.), and the title itself.

```ts
export function writeTitle(importance: string,text: string) {
    const title = document.createElement(importance);
    title.textContent = text;

    return title;
}
```

### Write Paragraphs

This utility function generates a paragraph by embedding a string within an HTML `<p>` tag. It is important to note that an array cannot be passed to create a series of paragraphs. This is typically handled by the view function that calls this utility function.

```ts
export function writeParagraph(text: string) {
    const paragraph = document.createElement("p");
    paragraph.textContent = text;

    return paragraph;
}
```