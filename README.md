# Примеры запуска отладчиков JS и TS

## JS в контейнере

``` docker compose up -d js ```

``` docker compose exec js bash```

``` node --inspect=0.0.0.0:9229 index.js ```


## TS в контейнере

``` docker compose up -d ts ```

``` docker compose exec ts bash```

``` node --inspect=0.0.0.0:9229 -r ts-node/register index.ts ```

## TS локально

``` node --inspect=9229 -r ts-node/register index.ts ```
