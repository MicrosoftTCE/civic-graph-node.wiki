Since multiple developers (who are not co located) are working on this product, we would like to follow this workflow:
* master branch is synced with the live application at [civicgraph.io]( http://civicgraph.io/)
* testing branch is synced with the testing application at [bit.ly/cgraphtest](http://civictest.azureweb3. sites.net/)
* development is being done out of the testing-environment branch
* every story gets its own branch
* upon completing a story - merge it to the testing branch
* deploy the changes to the testing branch
* upon approval of the changes - merge the testing to the master
* deploy the changes to the live environment

![](https://github.com/microsoftny/civic-graph/blob/test-environment/screenshots/Civic%20Graph%20git%20workflow.jpg)

**Database:**
* The database URLs and credentials will be given to our collaborators.