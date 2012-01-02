If you want to sort by a belongs to relationship add the table name to the order argument. For example assuming a user belongs to a company:

```ruby
@users = User.joins(:company).sorted(params[:sort], "companies.name ASC").page(params[:page])
```

When generating links using the `link_to_sorted` method you should specify the table for every attribute you use as well otherwise you will probably get an ambiguous column name error.

```erb
<th class="ui-state-default"><%= link_to_sorted "Company name", 'companies.name' %></th>
<th class="ui-state-default"><%= link_to_sorted "Users name", 'users.name' %></th>
```
