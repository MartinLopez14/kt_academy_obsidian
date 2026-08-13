
Video to explain https://www.youtube.com/watch?v=8y54h2JrIMU

![[how_elements_flow_image.png]]

This diagram shows te mental model. the vertical lines are the steps. The rocket emoji shows when a operation is fired. 

1. Starting Flow step (green line going up). Opening flows always are going up and you can see that the onStart operation is fired here as expected.
2. 1st element on the flow, each of the map filter and onEach operation are fired.
3. request next element (white dotted line going up)
4. 2nd element on flow, only map and filter are fired because for this element did pass the predicate in filter so doesn't continue.
5. request next element
6. 3rd element, same as first goes all the way through.
7. Request next element
8. No more elements so closing the flow. Here we can see the onCompletion operation is fired.
