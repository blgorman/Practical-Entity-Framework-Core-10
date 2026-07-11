# Errata: Page 217, Task 1, Step 1 (Get a Single Category Using the Find Method)

The book says to add the `GetCategoryById_Find` method (Listing 6-3) to your `Application.cs` file. That's incorrect.

The method actually belongs in `ReadOperationsMenu.cs`, under `Features/CRUD/`.

Look for the existing `GetCategoryById_Find` method in that file and update it as shown in Listing 6-3, rather than adding it to `Application.cs`.
