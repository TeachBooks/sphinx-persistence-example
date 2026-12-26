# Checkboxes in the text

You can put a checkbox anywhere in your text. This helps on a long page, because a reader may need several sessions to finish it. With a checkbox at the end of each part, the reader can see how far they got.

Type the checkbox where you want it, in a Markdown page or in a Markdown cell of a notebook:

```md
Install Mesa {checkmark}`Installed` before you continue.

{checkmark}`Mark 1.1 as done <1-1>`
```

The text in front of `<` is the label that the reader sees. The name between `<` and `>` is optional. The extension saves the tick under this name, so you can change the label later and readers keep their tick. Every checkbox on a page needs its own name. You do not have to turn on a setting for this.

## 1.1 Set up the model

Install Mesa {checkmark}`Installed` before you continue. This checkbox sits inside a sentence.

In this part you would then create the model and its agents. The checkbox below belongs to the whole part.

{checkmark}`Mark 1.1 as done <1-1>`

## 1.2 Run the model

In this part you would run the model for a number of steps. Tick the checkbox at the end of this part, and then reload the page. The tick is still there.

{checkmark}`Mark 1.2 as done <1-2>`

## 1.3 Look at the results

In this part you would plot the results and explain them. The checkbox below is the last one before the "Mark this section as complete" checkbox of the whole page.

{checkmark}`Mark 1.3 as done <1-3>`

## Things to remember

This part does not have a checkbox, because the author did not type one here.
