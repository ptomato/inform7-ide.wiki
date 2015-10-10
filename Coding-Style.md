Here is the coding style guideline for contributing to the Inform 7 Gnome GUI. I will add things as I think of them.

It may happen that existing code doesn't conform to the style guide. Don't make new commits just to change the coding style, but if you are editing a section, please edit it to follow the style guidelines as well. Please make sure that new code conforms to the style guide.

* Don't use `gchar`, `gint`, etc.
    * See Havoc Pennington's comment here: <http://stackoverflow.com/a/2800318/172999> Use native C types such as `char`, `int`, `unsigned`, `double`, `size_t`. _Do_ use `gboolean` and `gpointer`.

* Indent using tabs.

* Break lines only if the function call contains items that should logically be displayed one per line, such as setting multiple properties in a `g_object_set()` call, or if the rest of the line contains important information that might be missed if the reader had to scroll to the right.

* In comments or long strings, don't run over 80 characters in a line.

* Indent by an extra tab after a line break in mid-statement.
    * No need to indent after a word-wrapped comment.

* No space between keyword and parenthesis, or function call and parenthesis.

* In function definitions, put the name of the function in column 1 (return type on the line above) and the opening brace on a second line.

* One-line clauses without braces are allowed, but not mandatory.

* Document new functions Gtk-Doc style.
    * Description of the parameters is allowed to be more succinct than would be acceptable in public API documentation.
    * You don't have to document one-off foreach and similar functions that are declared static. They can suffice with a comment like `/* Helper function: dump each gronk's flep to the output pipe. */`

* Try to name `GFile *` variables ending in "file", whereas `char *` variables that refer to a file should end in "path" or "filename".

## Example ##

    /**
     * i7_gronk_get_flep:
     * @self: the #I7Gronk
     * @plippy: whether to return the plippy flep or the non-plippy flep
     *
     * Gets one of the fleps associated with the gronk.
     *
     * Returns: (transfer none): a string containing the requested flep. Don't free.
     */
    const char *
    i7_gronk_get_flep(I7Gronk *self, gboolean plippy)
    {
        I7_GRONK_USE_PRIVATE;
        if(plippy)
            return priv->plippy_flep;
        return priv->non_plippy_flep;
    }
