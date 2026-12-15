> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/llms.txt).

# Percona certified images

This page lists Percona’s certified Docker images that you can use with Percona Operator for MongoDB.

To find images for a specific Operator version, see [Retrieve Percona certified images](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/image-query.md).

Starting with version 1.24.0, a release also has security-build tags. See [Operator security builds](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/security-builds.md).

**Images released with the Operator version 1.24.0**:

| Image                                                  | Digest                                                           |
| ------------------------------------------------------ | ---------------------------------------------------------------- |
| percona/percona-server-mongodb:8.3.17-5                | 132eddf1ba88bd0c7cbde8b63c4e4ec708812cd98ff0076eb03e5eb0e9ebfdd6 |
| percona/percona-server-mongodb:8.3.17-5 (ARM64)        | c16001b37459e089d8624f7a3f56e3eaf8cf71568c97cc9120b27023f55b8251 |
| percona/percona-server-mongodb:8.0.38-16               | 391fac43ffc332fdea8e08db4f52ba0139b2eee5eaea3e4b3c7ecd902f0b057d |
| percona/percona-server-mongodb:8.0.38-16 (ARM64)       | 7b3c05b83097faf906d979809d42129b0a39f87d035ecda2bee95179b40a005e |
| percona/percona-server-mongodb:7.0.48-25               | 28253f4ddd980ce60985163a69294e9d60f3e6111832baf97ca9ab293d6476a0 |
| percona/percona-server-mongodb:7.0.48-25 (ARM64)       | 5151c2364c97b81c0a1c3907ce1b557f7471aa748878fb0ab3dea03e61f111fe |
| percona/fluentbit:5.2.1-1                              | 9316f709aaf62a6cd41684e707a6b72f206b6b8264aace0c09a153866279810f |
| percona/fluentbit:5.2.1-1 (ARM64)                      | 23a54f92eb1b489bde2b7fd89c0c942f939ebd4c5018316685b765780479964c |
| percona/pmm-client:3.11.0                              | 39c7a93467cfbbd85603c788011acc09efdf18c2208824486f2aff0c00d63fd4 |
| percona/pmm-client:3.11.0 (ARM64)                      | fe1097d4ad6966b31a3bf4c907cb583ca64fb24e25a7a5f32ae22b5382662c8c |
| percona/pmm-server:3.11.0                              | 7acf355d224bd41531e4b2bd5769caf64db9e24ee403d53d8a97f3ccfd5fcef6 |
| percona/pmm-server:3.11.0 (ARM64)                      | 855278c3fc43118628926ad266de69cecaa36cce7a87afff857eb03278ff061b |
| percona/percona-backup-mongodb:2.17.1                  | 3ecfb2b3fc82cd9fb760cc41e245dfe04587a7a31927afe4ee57e1eda3243eec |
| percona/percona-backup-mongodb:2.17.1 (ARM64)          | 9c7ae8407205944535efd275ca52c5c4c2393bbb205f79d7c96bec144eec6176 |
| percona/percona-clustersync-mongodb:1.1.1              | 26e61d850349fd627f9729bf1c45a321dd3cbfe78d718400a1e1fe375c82ca15 |
| percona/percona-clustersync-mongodb:1.1.1 (ARM64)      | f4770df9120752dcc949a1d94822b56b8923e047461d8702a9f38dd4062e8a0c |
| percona/percona-search-mongodb:1.79.1-4                | 48c5759ddd28f1b1dbad1f639985e275cd5df7a71222700606bf20bb9d872a1d |
| percona/percona-search-mongodb:1.79.1-4 (ARM64)        | c44bb449b0ec53222509d3df61cab7c0c24dabe85639388331427e8c7ec8c472 |
| percona/percona-server-mongodb-operator:1.24.0         | 7485faead4f1df2817724c9835a9ab880b01f00176ca0ad6fb8ae7e45bf324e9 |
| percona/percona-server-mongodb-operator:1.24.0 (ARM64) | d055e83bcbc55a2baf0d91dd31699378c8cf78e83eb5d2dda7b7a6dd7ef12b8a |

## Image tag format

Image tags have the format:

`[component_name]-[component_version]`

where:

- `component_name` is the name of the component. For example, `percona-server-mongodb`
- `component_version` is the version of the component. For example, `8.0.4-1`.

Note, that PMM Client images have their own tags. They contain the version of PMM.

[Find images for previous versions](https://docs.percona.com/legacy-documentation/)
