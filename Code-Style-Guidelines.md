In an attempt to make the code style in this mod more unified, this guide will outline how code should be styled in this repository. (Right now a lot of the code does not follow these guidelines)

THIS PAGE IS WIP AND SUBJECT TO CHANGE

## Naming conventions
Variable names and method names should be in `camelCase` with the exception of final variables which should be in `UPPERCASE` with words separated by `_`
`public int variableName` becomes `public final int VARIABLE_NAME`
Classes should always have capital letters for each word, ex. `ClassName`
Class names should begin with the name of the base class they extend, ex. A class that extends `ItemSword` should be named `ItemClassName` not `ItemSwordClassName`, as `ItemSword` extends `Item`
Unlocalized and registry names should always be `lowercase`
Anything located in the `resources` folder should be `lowercase`

## Brackets
`{` should be on the same like as if statements, methods, classes, etc.
```
if (statement) {
   code block
}
```
Exceptions of this is where they are used simply for visual reasons such as when using `GL11.glPushMatrix()`
So ex. this is acceptable as the curly brackets are used entirely for visual reasons and are not needed
```
GL11.glPushMatrix();
{
   code block
}
GL11.glPopMatrix();
```
## Spacing
`,` should always have a space after them, ex. `methodName(par1, par2, par3)`
Operators should always have spaces between them, ex. `var1 = 2`, `1 + 1`, `true == false`, etc.
`if` statements should be spaced like so `if (statement) {`, there should be a space between the `if` and the `(` the `{` should have a space between the `)`. There should not be a space between the `(`, the `statement` and the `)`
Example of incorrect spacing `if(statement){` and `if ( statement ) {`

When creating methods they should follow the same rules as `if` statements. When calling methods there should not be a space between the method name and the `(`

## Indentation
Any indentation should be done with 4 spaces and not a tab character, this can be set in your IDE settings.

When making a comma separated list of variables like
```
public final String
STRING_1 = 
```

## Comments
This one has a lot less strict guidelines, any methods created should be commented giving an explanation of what the method does, what each parameter is for and what it returns. Overridden methods do not need comments. Your IDE should auto generate a comment template for the method when typing `/**` and pressing enter; above the method. 
Ex.
```
/**
 * 
 * @param par1
 * @param par2
 * @param par3
 * @return
 */
public int methodName (int par1, int par2, int par3) {
```