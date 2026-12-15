# Attributes

 -  In HTML, attributes provide ***additional information*** about elements. 
-  They are always written in the `opening tag` and usually come in `name="value"` format.

Here are the main types of HTML attributes:


## Global Attributes 
    
-  These can be used on almost all HTML elements.

```
                id              –   Unique Identifier
                class           –   Not unique Indentifier
                style           –   Inline CSS
                title           –   Extra information (tooltip)
                tabindex        –   Tab order
                hidden          -  hide the text
                contenteditable –   Makes content editable
```
## Element-Specific Attributes
    
-    These are used only with specific HTML elements.

      👉 Example: `<a>` (Anchor Tag)

                href        –   URL link
                target      –   _blank, _self
                download    –   Download file

```
        <a 
           href="./teachboard.html"
           target = "_blank"
        > 
          Teacher board
        </a>
```

        👉  Example: `<img>`

                src     – Image source
                alt     – Alternative text
                width   - increase image size X-axis, 
                height  - increase image size Y-axis,

 ```               
                <img 
                   src="image.jpg" 
                   alt="Sample Image" width="200"
                />
```
            
##    Boolean Attributes
    
-    👉  These do not require a value. If present, they are considered true.

                disabled
                checked
                readonly
                required
                autoplay
                          

        

