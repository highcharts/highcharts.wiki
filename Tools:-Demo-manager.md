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

## Testing local changes from master

Note that this assumes the demo-manager repo is in the same directory as the Highcharts repo.

* Run `npm i` in both the root and `frontend` directory.
* `cd frontend` (the rest of the scripts are run from the `frontend` directory.
* `npm run build-samples` to build required samples files.
* (Set `CODE_PATH=http://localhost:3031` in `.env.development` to use code from utils)
* `npm run dev` to start the dev server

