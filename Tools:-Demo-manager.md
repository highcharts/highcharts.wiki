# Tools: demo-manager

## Init
clone the [highcharts-demo-manager repo](https://github.com/highcharts/highcharts-demo-manager)

## Building demos for production
Update samples.download.yml with release tags to use when building the demos

Run `node getSamples` to download highcharts/samples into the highcharts folder

```sh
cd frontend && npm run build-samples
cd frontend && npm run export
```

See https://github.com/highcharts/highcharts-demo-manager/blob/master/frontend/README.md for further instructions
