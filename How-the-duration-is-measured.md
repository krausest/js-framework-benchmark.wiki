# Goal
This benchmark tries to measure the duration of some table operations in the browser. That means we want to compute the duration starting from the click event until all repainting has finished. 
An alternative approach would be to measure just the javascript duration. We're not going this approach since we're interested in the complete client side duration (wall clock) and that includes the duration for rendering.
Let's take a look at the performance tab:
<img width="1263" alt="Screenshot 2023-09-21 at 9 03 24 PM" src="https://github.com/krausest/js-framework-benchmark/assets/3374055/26d9d8cc-3b4a-4c41-9967-011151a37c6d">
The selection shows what we want: The duration is the timespan from the start of the click to the end of the paint event.
Painting events are colored green. So we're looking for the end of the green bar.
Chrome automation tools like puppeteer, playwright and webdriver can log the same events that the performance tab uses for its display.

# Some more details
The click event is pretty easy to identify and the invariant is that there must be exactly one such event. We're interested in the start timestamp of that event.
Some frameworks will perform the javascript logic during the click event which is the simplest case shown above.
Other frameworks can delay javascript logic and execute them in a request animation frame callback or a timer event like shown here:
<img width="1263" alt="Screenshot 2023-09-21 at 9 18 10 PM" src="https://github.com/krausest/js-framework-benchmark/assets/3374055/c8ecff4f-0c7b-49b0-8303-06e2a1a1b2ff">
Can you spot the problem? There are two green bars. A small one after the click and the other after the timer. We're interested in the second green bar. 

# Specification
Due to some changes prior to chrome 117 there's now a commit event that marks the end of rendering:
![Screenshot 2023-09-26 at 8 10 58 PM](https://github.com/krausest/js-framework-benchmark/assets/3374055/a15fec9d-e758-44ef-bb57-2ba99451f8e1)

Duration is measured as the difference between the start of the click event and the first commit event that follows the last fireAnimationFrame, timerFire, layout or functioncall event. If no commit event is found this way take the last commit event. Only events of the main browser process are processed.

# Unit tests

There are a few unit tests for that logic implemented in computeDuration.test.ts. We'll go through them here. The selection displays the duration we're measuring.

## Ignore events from other processes
cample causes a commit event on other processes. We're only processing events of the main browser process, i.e. the events outside the selection are ignored.
![Screenshot 2023-09-26 at 8 24 15 PM](https://github.com/krausest/js-framework-benchmark/assets/3374055/5a7752d9-4e38-433c-a371-e0b8fda011df)

## Use the commit event after the layout event
Better react has two commit events. A very small one near the blue line and a second after function call and layout. The second commit is used, since it's the commit after the layout.
![Screenshot 2023-09-26 at 8 28 11 PM](https://github.com/krausest/js-framework-benchmark/assets/3374055/984a342b-1ed1-4c70-aa9e-9d42e65fba37)

## Use the commit event after the functioncall event
Select causes no layout event for most frameworks. For arrowjs we want the commit after the function call (below the timer):
![Screenshot 2023-09-26 at 8 48 56 PM](https://github.com/krausest/js-framework-benchmark/assets/3374055/467b13c8-a426-4037-b27d-ea7597c46030)

## Use the commit event after the fireAnimationFrame event
dojo issues two commit events. The first after a layout event, but then a fireAnimationFrame event causes a second commit, which we take as the end point:
![Screenshot 2023-09-26 at 9 09 57 PM](https://github.com/krausest/js-framework-benchmark/assets/3374055/ffe84e6d-96eb-4781-b38d-7aec74ff8049)
If we zoom in we see both commits:
![Screenshot 2023-09-26 at 9 11 50 PM](https://github.com/krausest/js-framework-benchmark/assets/3374055/d779035f-ae7c-4c89-b7bc-266df3adc542)

## Ignore timer with no following commit
blazor-wasm has a timer callback that doesn't cause any rendering. We're using the commit event before that timer.
![Screenshot 2023-09-26 at 9 19 34 PM](https://github.com/krausest/js-framework-benchmark/assets/3374055/c5a967ef-5932-4643-94c6-c17480eeedae)

## Ignore second commit after hit test
Some frameworks have hit tests and a commit following the hit test. We're ignoring this combination since we're using the first commit after a fireAnimationFrame, timerFire, layout or functioncall.
![Screenshot 2023-09-26 at 9 22 54 PM](https://github.com/krausest/js-framework-benchmark/assets/3374055/82afd5ac-cd4a-488d-b409-2eb6fb22b4d8)


# Links
* Disussions for this WIKI page: https://github.com/krausest/js-framework-benchmark/discussions/1381 
* Overiew RenderingNG: https://developer.chrome.com/articles/renderingng-architecture/#rendering-pipeline-structure
* Trace format: https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/preview?pli=1#heading=h.yr4qxyxotyw
