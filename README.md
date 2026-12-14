# Simple Interest Calculator

A small command-line calculator, written in Bash, that computes simple interest from a principal amount, an annual rate of interest and a time period in years.

## Input

- `p`: principal amount
- `t`: time period in years
- `r`: annual rate of interest

## Output

- `simple interest = p * t * r`

The script takes `r` as a whole-number percentage (for example, `5` for 5%), so it divides the result by 100. It uses integer arithmetic: enter whole numbers, and any decimal part of the result is dropped.

## Usage

```bash
chmod +x simple-interest.sh
./simple-interest.sh
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

Licensed under the [Apache License 2.0](LICENSE).
