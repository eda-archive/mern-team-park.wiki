# Technologies and Technical Challenges

### Backend
- **Mongo DB**:  cross-platform document-oriented database to facilitate storing data in JSON-like documents.
- **Node**: JavaScript runtime environment which allows multiple events to occur concurrently by utilizing Javascript's asynchronicity.
- **Express**: web application framework for Node, which turns the backend into an API that the frontend will use to retrieve information.

### Frontend
- **React**: declarative, efficient, and flexible JavaScript library which allows to compose complex UIs from small and isolated pieces of code called “components”.
- **Redux**: predictable state container for JavaScript apps which helps to write applications that behave consistently, run in different environments, and are easy to test.
- **Materialize**: modern responsive frontend framework created and designed by Google.

### Technical Challenges

#### Materialize implementation to React

However, the framework provides detailed documentation, in most of the cases implementing a Materialize feature to the Frontend engineered with React was challenging. Every time before implementing a feature, we had to consider the Redux Lifecycle and attach the appropriate attributes and class names to the HTML elements accordingly. 

##### Implementation of feature discovery
```
  featureDiscoveryShow() {
    const featureDiscovery = document.getElementById('feature-discovery');
    if (featureDiscovery.M_TapTarget === undefined) M.TapTarget.init(featureDiscovery)
    featureDiscovery.M_TapTarget.open()
  }

  render() {
    const featureDiscovery = this.props.currentUser !== undefined && 
                             (this.props.currentUser.groups.length < 1 || 
                             this.props.currentUser.interests.length < 1) ? (
      <>
        <div className="fixed-action-btn direction-top active">
          <div className="feature-discovery-trigger">
            <button onClick={this.featureDiscoveryShow} id="menu"
              className="waves-effect waves-light btn-large btn-floating pulse" >
              <i className="material-icons">help_outline</i>
            </button>
          </div>
        </div>

        <div id="feature-discovery" className="tap-target" data-target="menu">
          <div className="tap-target-content">
            <h5>Welcome to ReBond!</h5>
            <p>To get started add interests and join or create a group.</p>
          </div>
        </div>
      </>
    ) : null;
```

##### Implementation of collapsible group list

```
    componentDidMount() {
      this.props.fetchGroups(this.props.currentUserId)
        .then(() => {
          this.attachCollapsibleHandles();
        })
    }
  
    componentDidUpdate(prevProps) {
      if (prevProps.groups !== this.props.groups) {
        this.attachCollapsibleHandles();
      }
    }
  
    attachCollapsibleHandles() {
      const options1 = {
        onOpenStart: (elem) => {
          this.props.fetchGroup(elem.dataset.id);
        },
        inDuration: 300,
        outDuration: 200
      };

      M.Collapsible.init(this.Collapsible1, options1);
    }
```