# RedisCache

Shopping basket API in ASP.NET Core 8 that uses Redis as its data store, through `IDistributedCache`. This is a study project.

## Endpoints

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/api/Basket/{userName}` | Returns the user's basket, or an empty one |
| `POST` | `/api/Basket` | Creates or replaces a basket |
| `DELETE` | `/api/Basket/{userName}` | Deletes the basket |

Each basket is stored as JSON under the user name. The total price is calculated from the items.

## Running locally

You need the .NET 8 SDK and Docker.

```bash
docker run -d -p 6379:6379 redis
dotnet run --project RedisCache --launch-profile http
```

Then open `http://localhost:5094/swagger`. The Redis address is set in `RedisCache/appsettings.json`.

## Example

```json
{
  "userName": "alejandro",
  "items": [
    { "productId": "1", "productName": "Keyboard", "price": 150.0, "quantity": 2 }
  ]
}
```

## Stack

.NET 8, ASP.NET Core Web API, Redis (StackExchange.Redis), Swagger
