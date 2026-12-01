# Examples

These scenarios use illustrative data. Check the real project's code and evidence before making equivalent claims in a review.

## Review a first commit

A new parser library's README describes `parse("")` as returning an empty list. While the library is still a proposal, use that call to explain the intended interface. Once the first implementation lands, run the example through the package's public API.

Another repository starts with an existing Rust CLI that writes reports and a Python library that reads them. The format guide says report IDs are strings, and a report from the previous release contains the ID `"007"`. To review a reader change, load that report through the public Python API and check that the ID keeps its leading zeros. If the writer also changes, read a newly generated report the same way.

## Explain the actual path

A user asks whether a deployment uses a new configuration file.

> The chart renders a new configuration file. The values you pass to Helm can override defaults in that file. If the deployment values still specify the old mail server, the rendered file will keep that address.

Use that same deployment to explain the default and the override. If the user wants to know where the value came from, show the two inputs and the relevant line in the rendered file.

## Explain a feature before reviewing it

> When the user clicks Export, the API stores an export request and returns its ID. A worker writes the file later. The page uses the ID to check the status and shows a download link when the worker has saved the file.

A review of this flow can then ask which component owns the status and what the page sees if file creation fails.

## Write a confirmed finding

> The worker marks the export complete before it deletes the temporary file. If deletion fails, the retry reads the completed status and returns. The file stays on disk.

If the code leaves the retry behavior unclear, ask whether the next run checks whether the file still exists.

## Choose a safeguard with HERO

- A workflow that approves a specific file needs to check the content as well as the length. Two different files can have the same size. A digest check is useful when the approval contains the expected digest and the result controls whether the upload becomes available.
- A profile sync can return immediately when there is nothing to write. If the change adds a second read even for that case, describe when the request pays for the extra query and why the result is unused.

## Draft a reply

> Thanks for the report. A small PR that retries cleanup after a failed delete would address the retained files. If you would like to work on it, a test that fails the first delete and succeeds on the next run would make the behavior easy to verify.
