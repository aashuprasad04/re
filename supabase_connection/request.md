# Supabase REST API with Python


```py
import requests

BASE_URL = "https://mofxjzremvuivjaisnyc.supabase.co/rest/v1"
API_KEY = "sb_publishable_A-iGwxUMWBgVZlPXICsSlw_0DBwpIfp"

table_name = "User"
URL = f"{BASE_URL}/{table_name}"

headers = {
    "apikey": API_KEY,
    "Content-Type": "application/json",s
    "Prefer": "return=representation",
}

data = {"name": "Rahul", "age": 22}

response = requests.post(URL, headers=headers, json=data)

print(response.status_code)
print(response.json())
```
```py
headers = {
    "apikey": API_KEY,
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json",s
    "Prefer": "return=representation",
}
```

<br><br>


## 1. Import Requests

```python
import requests
```

The `requests` library is used to send HTTP requests to the Supabase REST API.

## 2. Supabase Configuration

```python
BASE_URL = "https://YOUR_PROJECT.supabase.co/rest/v1"
API_KEY = "YOUR_PUBLISHABLE_KEY"

table_name = "User"
URL = f"{BASE_URL}/{table_name}"

headers = {
    "apikey": API_KEY,
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json",
    "Prefer": "return=representation",
}
```

**Explanation:**
- `BASE_URL`: Supabase REST API URL.
- `API_KEY`: Supabase publishable API key.
- `table_name`: Database table name.
- `URL`: Complete API endpoint.
- `headers`: Authentication and request configuration.

## 3. Insert Data (POST Request)

```python
data = {
    "name": "Rahul",
    "age": 22
}

response = requests.post(URL, headers=headers, json=data)

print(response.status_code)
print(response.json())
```

The POST method is used to insert new records into a Supabase database table.


## 4. HTTP Status Code

```python
print(response.status_code)
```

An HTTP status code is a three-digit number returned by the server to indicate whether an HTTP request was successful or failed.

### Common HTTP Status Codes

| Code | Name | Meaning |
|---|---|---|
| 200 | OK | Request successful |
| 201 | Created | New record created |
| 204 | No Content | Successful request, no response body |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication failed |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Data conflict |
| 500 | Internal Server Error | Server-side error |

## 5. Common Error: 401 Unauthorized

**Example:**

```text
401 Client Error: Unauthorized for url:
https://YOUR_PROJECT.supabase.co/rest/v1/test01
```

**Possible causes:**
- Invalid API key.
- Incorrect project URL.
- Missing authentication headers.
- Incorrect API permissions.

Check your Supabase URL, API key and database permissions.

## 6. Row Level Security (RLS)

Row Level Security (RLS) controls which users can access or modify records in a database table.

### Enable RLS

```sql
ALTER TABLE public.test01
ENABLE ROW LEVEL SECURITY;
```

### Allow INSERT Operation

```sql
CREATE POLICY "Allow anon insert"
ON public.food_entry
FOR INSERT
TO anon
WITH CHECK (true);
```

This policy allows anonymous users to insert records into the `food_entry` table.

### Allow SELECT Operation

```sql
CREATE POLICY "Allow read food_entry"
ON public.food_entry
FOR SELECT
TO anon
USING (true);
```

This policy allows anonymous users to read records from the `food_entry` table.

**Note:** These example policies allow unrestricted anonymous access for the specified operations. Use appropriate restrictions for production applications.
