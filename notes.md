FindAndReplaceTest

RecipeRunCycle.editSources

Applying Recipe!!
```
                        TreeVisitor<?, ExecutionContext> visitor = recipe.getVisitor();
                        // set root cursor as it is required by the `ScanningRecipe#isAcceptable()`
                        visitor.setCursor(rootCursor);

                        after = recipeRunStats.recordEdit(recipe, () -> {
                            if (visitor.isAcceptable(source, ctx)) {
                                // propagate shared root cursor
                                //noinspection DataFlowIssue
                                return (SourceFile) visitor.visit(source, ctx, rootCursor);
                            }
                            return source;
                        });
```

* Create a new SourceFile instance with the same Id.


RewriteTest.rewriteRun

Make sure that Result is correct!!
```
            for (Result result : allResults) {
                if ((result.getBefore() == null && source == null) ||
                        (result.getBefore() != null && result.getBefore().getId().equals(source.getId()))) {
                    if (result.getAfter() != null) {
                        String before = result.getBefore() == null ? null : result.getBefore().printAll(out.clone());
                        String actualAfter = result.getAfter().printAll(out.clone());
                        String expectedAfter = sourceSpec.after == null ? null :
                                sourceSpec.after.apply(actualAfter);
                        if (expectedAfter != null) {
                            String expected = sourceSpec.noTrim ?
                                    expectedAfter :
                                    trimIndentPreserveCRLF(expectedAfter);
                            assertContentEquals(result.getAfter(), expected, actualAfter, "Unexpected result in");
```

Preconditions.check(Visitor, Visitor) does:

1. visit with the first visitor
2. if the first visitor works (= returns a different tree instance), the second visitor will be used

So, one use case: if the first vistor finds an expected node, the second visitor 
 

AddCommentToMethodTest (using DeclaresMethod<MethodMatcher>)

When found by a recipe matcher, use `SearchResult.found(cu)` to create a new instance with the same ID and a "found" marker.

```
    @Override
    public J visit(@Nullable Tree tree, P p) {
        if (tree instanceof JavaSourceFile) {
            JavaSourceFile cu = (JavaSourceFile) tree;
            for (JavaType.Method method : cu.getTypesInUse().getDeclaredMethods()) {
                if (methodMatcher.matches(method)) {
                    return SearchResult.found(cu);
                }
            }
        }
        return (J) tree;
    }
```