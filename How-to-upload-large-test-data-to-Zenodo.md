Any large datasets needed for regression or integration testing should be stored in OpenFE's [Software Dev Testing Zenodo Community](https://zenodo.org/communities/openfedev/records?q=&l=list&p=1&s=10&sort=newest). 


Each new test dataset should be its own Zenodo entry. If you are simply updating or extending an existing dataset, please see [Updating an existing dataset](#update_existing).


## Adding a new dataset
- Compress your data with a descriptive name. You can upload multiple zipped artifacts to a single zenodo upload, but only do this if you want the data to be version-controlled together. For example, the following data is the same test dataset, but represented in two different file structures:

```
tar -czvf rbfe_results_serial_repeats.tar.gz rbfe_results_serial_repeats/`
`tar -czvf rbfe_results_parallel_repeats.tar.gz rbfe_results_parallel_repeats/`

```

- Go to https://zenodo.org/communities/openfedev and click "New upload"
- Fill out all required information, and add a detailed description.
- We follow semantic versioning for our test data, so new datasets will likely be `v1.0.0` (you may want to use `v0.1.0` in some early development situations).
- Click "Publish to Community". Metadata can be corrected after publishing, but if you need to make edits to the actual dataset(s), follow the instructions for [updating an existing dataset](#update_existing).

<a id="update_existing"></a>
## Updating an existing dataset
- Navigate to your existing dataset's Zenodo page, then click the orange "Edit" button.
- Upload your new dataset(s)
- Bump the version according to semantic versioning
- Create or update the CHANGELOG. Treat this like a software version release, in that you want other developers to understand the changes and their context!


