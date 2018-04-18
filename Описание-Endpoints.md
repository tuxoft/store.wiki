1.GET '/api/books':
Описание: получение списка книг.
параметры:
query: поисковая строка;
start: c какой записи возвращать;
pageSize: сколько записей возвращать;
Пример запроса:
<pre><code class="javascript">
/api/books/?query="aaa"&start=0&pageSize=10
</code></pre>
Пример ответа:
<pre><code class="javascript">
[
{
  'title':'Властелин колец',
  ...
}
]
</code></pre>

2. GET '/api
