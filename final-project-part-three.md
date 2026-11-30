| [Home](https://hanklin999.github.io/tswd-portfolio/) | [Data Visualization Examples](dataviz-examples) | [Critique by Design](critique-by-design) | [Final Project I](final-project-part-one) | [Final Project II](final-project-part-two) | [Final Project III](final-project-part-three) |

# Final Project III: Final Presentation

# The final data story

[**The Habitual Shopper**](https://carnegiemellon.shorthandstories.com/the-habitual-shopper-an-instacart-data-story/index.html) looks at what shoppers buy again, what they come back to, and what appears for the first time in their recorded order history.

# Changes made since Part II

In Part I, I wanted to see how often grocery shoppers buy the same things again. In Part II, I started looking beyond the previous order. For the final story, I focused on what that longer purchase history could tell us about the items in a basket.

I combined the three overlap charts into one so readers could compare products, aisles, and departments on the same scale. I also rebuilt the basket composition chart in Datawrapper and put the labels directly on the bar. To make the three product-history categories easier to understand, I created a fictional three-order scenario. It shows how products can stay in the basket, disappear for one order, or return later. For example, the chicken appears in Order 8, is absent from Order 9, and returns in Order 10.

## The audience

I wrote the story for product managers and analysts who work on grocery apps and recommendations. I used the findings to suggest features like Quick Reorder for recent purchases and Returning Favorites for items bought further back.

I also wanted regular grocery shoppers to follow the story. I shortened the text around the charts and used switching yogurt brands as an example of how the product can change while the aisle stays the same.

## Final design decisions

I highlighted the department line because its median overlap reached 71.7%. In the stacked bar, I put items bought last time next to items bought earlier. Their shares were almost identical at 30.5% and 30.6%. That comparison helped me see how much of the shopping pattern I would miss by looking at just one previous order.

## References

The [Data & Sources section](https://carnegiemellon.shorthandstories.com/the-habitual-shopper-an-instacart-data-story/index.html#group-section-Data-and-Sources-0bDtKPfrqb) explains the sample and links to the Instacart dataset. Photo credits appear alongside the images. The code and figures are in the [analysis repository](https://github.com/Hanklin999/the-habitual-shopper).

## AI acknowledgements

I used ChatGPT to edit wording, troubleshoot the Datawrapper embeds, and help create the fictional basket illustrations.

# Final thoughts

If I had more time, I would test the Returning Favorites idea with grocery shoppers. I’d like to know when a reminder about an older purchase would be helpful and when it would just get in the way.

[Open the Shorthand story in a new page](https://carnegiemellon.shorthandstories.com/the-habitual-shopper-an-instacart-data-story/index.html)

<script
  src="https://carnegiemellon.shorthandstories.com/the-habitual-shopper-an-instacart-data-story/embed.js"
  data-id="https://carnegiemellon.shorthandstories.com/the-habitual-shopper-an-instacart-data-story">
</script>