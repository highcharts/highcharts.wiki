# Tools: UMD configurations

## Content
[AMD configuration (RequireJS)](#user-content-amd-configuration-requirejs)

## AMD configuration (RequireJS)
```
<html>
    <head>
        <script src="require.js"></script>
        <script>
            require.config({
                packages: [{
                    name: 'highcharts',
                    main: 'highcharts'
                }],
                paths: {
                    'main': 'scripts/my-chart-script',
                    'highcharts': 'https://code.highcharts.com'
                }
            });
            require(['main']);
        </script>
    </head>
    <body>
        <div id="container"></div>
    </body>
</html>
```

File structure:
- index.html
- scripts/
  - my-chart-script.js
