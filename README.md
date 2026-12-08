# Documentation

1. Why a token is named --color-primary and not --blue?
   Tokens should be named by their semantic role or purpose (like primary) rather than their visual appearance (like blue) so that if you decide to change the brand color to red later, you only have to change the hex code in one place without renaming the variable everywhere.
   Why style with classes and not ids?s?
   Classes are reusable and have lower specificity, making them much easier to maintain and override in complex stylesheets, whereas IDs can only be used once per page and have very high specificity which causes CSS conflicts.
