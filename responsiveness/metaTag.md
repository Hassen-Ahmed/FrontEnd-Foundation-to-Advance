# Meta tag:

## 🎯 8. The only two things I MUST remember:

    - 1. Always include this meta tag for responsive design:

        ```html
        - <meta name="viewport" content="width=device-width, initial-scale=1.0">
        ```

    - 2. Without it, responsive CSS breakpoints won't work properly, especially on mobile.

# Without the meta tag:

    - a phone treats itself as 980px, different size for other screens as well.
    - (max-width: 80rem) may NEVER trigger
    - responsive styles won’t activate
    - layouts look “zoomed out”
