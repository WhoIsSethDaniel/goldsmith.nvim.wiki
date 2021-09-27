# Coverage Report

The following screencast shows Goldsmith can annotate the current buffer after running a coverage report, will store the coverage data, and can turn on annotations in buffers of files that were affected by the report. In this example the user types ":GoCoverage", the coverage report is generated, and the buffer changes to reflect the coverage report. The user then types ":GoCoverageFiles" which shows all the files affected by the report. The user then opens a buffer with one of the affected files and runs ":GoCoverageOn" which immediately shows the annotations for that buffer. The user then runs ":GoCoverageOff" which turns off annotations for that buffer, moves back to the previous buffer and turns off annotations there. Not shown: the command ":GoCoverageBrowser" which will generate the coverage report and display it in a web browser.

![Goldsmith coverage example](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-coverage-1.gif)

# Statusline Integration

The following screencast shows Goldsmith's statusline integration. The statusline starts off with 'G--' which shows that Goldsmith help to manage this buffer and that there is no coverage data for the open file. The user then runs ":GoCoverage" and the statusline changes to show that the job is running. It shows both that 1 job is running and a short description of that job. When the job completes the statusline shows that there is coverage data available for the current buffer.

![Goldsmith statusline example](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-statusline-1.gif)
