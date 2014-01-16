Image processing package. This part of dlib is under active development, but the main API is stable enough: we only add new functionality and make cosmetic changes.

dlib.image is most well-suited for computer scientist's everyday image manipulation tasks. It may be used as a plotting/rendering backend, or an easy to use texture loader for games and demos. It is not (and probably won't be) a full-blown graphics engine to compete with GEGL or Cairo. But if all you want is to write some pixels to PNG, dlib.image is the fastest way to get the job done without hassle.

### Usage example
```d
    import std.stdio;
    import dlib.image;

    SuperImage fillByHSVColor(SuperImage img)
    {
        foreach(x; img.row)
        foreach(y; img.col)
        {
            img[x, y] = hsv(180.0f, 1.0f, 0.4f);
        }
        return img;
    }

    void main()
    {
        image(100, 100).fillByHSVColor.savePNG("test.png");
    }
```