Posts and Pages are both held in the `posts` table. They are differentiated by their `type` and are otherwise the same. The creation and editing of them through different views and interfaces is handled by the routing and view layer. A `PostsRepository` exists purely to query them and is not used for persistence.

### Attaching Terms

The `Post` model has a `syncTerms()` method which can be passed an array of term ids. All these ids should belongs to terms that currently exist. In a form request the `PostRequest` object automatically creates new terms (identified by whether it's numeric or an alpha-numeric string) on-the-fly so an array of ids is what's left in the request object inside the controller. The actual logic for creating new terms on-the-fly is in the `TermsRespository` class.