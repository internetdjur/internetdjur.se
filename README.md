# internetdjur.se

The website content of [internetdjur.se](https://internetdjur.se)/[internetdjur.com](https://internetdjur.com).

## Development

```sh
npm install
npm start
```

This builds `src/` into `dist/` and serves it at http://127.0.0.1:8080. Only top-level files in `src/` are copied, so keep pages flat (e.g. `src/support.html`).

## CI

The [GitHub Actions workflow](.github/workflows/deploy.yml) builds `src/` into `dist/` on every push and pull request. On `master` it also uploads `dist/` to the `internetdjur.se` S3 bucket and invalidates both CloudFront distributions. It can also be run by hand from the Actions tab.

It needs these repository secrets:

- `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`: an IAM user that can `s3:PutObject`, `s3:PutObjectAcl` and `s3:ListBucket` on the bucket, and `cloudfront:CreateInvalidation`
- `CLOUDFRONT_DISTRIBUTION_SE` and `CLOUDFRONT_DISTRIBUTION_COM`: the distribution IDs
