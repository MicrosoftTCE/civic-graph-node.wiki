Since multiple developers (who are not co located) are working on this product, we would like to follow this workflow:
* master branch is synced with the live application at [civicgraph.io]( http://civicgraph.io/)
* testing branch is synced with the testing application at [bit.ly/cgraphtest](http://civictest.azureweb3. sites.net/)
* development is being done out of the testing branch
* every story or bug gets its own branch
* when a story is complete - merge it to the testing branch
* deploy the changes to the testing environment
* upon approval of the changes - merge the testing branch to the master branch
* deploy the changes to the live environment

![](https://github.com/microsoftny/civic-graph/blob/test-environment/screenshots/Civic%20Graph%20git%20workflow.jpg)

**Database:**
* The database URLs and credentials will be given to our collaborators.