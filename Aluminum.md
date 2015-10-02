## Aluminum Was Not Generating

We had some problems generating Aluminum. So we created a file called TConstruct-Ores.json and placed it in config/cofh/world. We immediately saw retrogen upon server restart.

`{`
    `"aluminum": {`
        `"template": "uniform",`
        `"block": {`
            `"name": "TConstruct:SearedBrick",`
            `"metadata": 5`
        `},`
        `"clusterSize": 4,`
        `"numClusters": 11,`
        `"minHeight": 44,`
        `"maxHeight": 62,`
        `"retrogen": "true",`
        `"biomeRestriction": "none",`
        `"biomes": [],`
        `"dimensionRestriction": "blacklist",`
        `"dimensions": [`
            `-1,`
            `1`
        `]`
    `}`
`}`