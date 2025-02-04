This view serves as template for any project presentation. Project page can content multiple paragrpahs as well as a screenshots gallery. If possible projects should start with a short looping video (with autoplay enabled) to add movement and grasp attention from the first line rendered (right after the project's title. 

## Content Format

``` ts
export type ProjectContent = {
    readonly name: string;
    readonly tagline: string;
    readonly path: string;

    readonly paragraphs: ReadonlyArray<string>;
    readonly heroVideo: ReadonlyArray<string>;
    readonly imageGallery: ReadonlyArray<string>;
}
```