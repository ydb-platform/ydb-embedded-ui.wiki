You can use app as a package and extend it with your own components - navigation, additional pages, settings.

### Install

```
npm install ydb-embedded-ui
```

### Basic usage example for single-cluster app

```js
import ReactDOM from 'react-dom/client';
import {SingleClusterApp as App, ErrorBoundary, configureStore} from 'ydb-embedded-ui';

import 'ydb-embedded-ui/dist/styles/index.scss';

const {store, history} = configureStore({singleClusterMode: true});

function render() {
  const container = document.getElementById('root');
  if (!container) {
    throw new Error("Can't find root element");
  }

  const root = ReactDOM.createRoot(container);

  root.render(
    <ErrorBoundary>
      <App store={store} history={history} />
    </ErrorBoundary>,
  );
}

render();
```

For multi-cluster version replace `SingleClusterApp` with `MultiClusterApp` and pass `singleClusterMode:false` to `configureStore`

### Add additional pages or replace existing

Add `AppSlots.RoutesSlot` as an `App` child, define your own routes there or redefine existing ones:

```js
import {SingleClusterApp as App, AppSlots} from 'ydb-embedded-ui';

root.render(
  <App store={store} history={history}>
    <AppSlots.RoutesSlot>
      <Route path="/my-page-route">
        <MyPage />
      </Route>
      <Route path="/some-existing-route">
        <MyPage />
      </Route>
    </AppSlots.RoutesSlot>
  </App>,
);
```

Also you can you can modify pages slots, this way you can also use existing components:

```js
import {SingleClusterApp as App, AppSlots} from 'ydb-embedded-ui';

root.render(
  <App store={store} history={history}>
    <AppSlots.ClusterSlot>
      {({component}) => {
        return <MyPage component={component} />;
      }}
    </AppSlots.ClusterSlot>
  </App>,
);
```

### Update default components with `componentsRegistry`

You can replace some of app components with `componentsRegistry`. To work properly new component should have the same props as replaced components:

```js
import {componentsRegistry} from 'ydb-embedded-ui';

componentsRegistry
  .set('StaffCard', MyStaffCard)
  .set('AsideNavigation', MyAsideNavigation)
  .set('ErrorBoundary', MyErrorBoundary);
```

### Add additional settings

```js
import {produce} from 'immer';
import {getUserSettings, SingleClusterApp as App} from 'ydb-embedded-ui';

const settings = getUserSettings({
  singleClusterMode: true,
  codeAssistantConfigured: false,
});

const mySettings = produce(settings, (draft) => {
  // modify settings
});

root.render(<App store={store} history={history} settings={mySettings} />);
```

### Modify api

```js
import {configureStore, MultiClusterApp as App, YdbEmbeddedAPI} from 'ydb-embedded-ui';

class MyApi extends YdbEmbeddedAPI {
    customApi: MyCustomApi;

    constructor() {
        super({config: {withCredentials: true}, webVersion: true});

        this.customApi = new MyCustomApi();
    }
}

const {store, history} = configureStore({api: new MyApi()});

root.render(<App store={store} history={history} />);
```

### Configure app in `uiFactory`

You can pass a list of functions to `uiFactory`. Some of them add completely new features (e.g. `onCreateDB`). Other have some default values, that can be overrided (e.g. `getMonitoringLink`)

```js
import {MultiClusterApp as App, configureUIFactory} from 'ydb-embedded-ui';

configureUIFactory({
    onCreateDB: getCreateDBDialog,
    onEditDB: getEditDBDialog,
    onDeleteDB: getDeleteDBDialog,

    onAddCluster: getAddClusterDialog,
    onEditCluster: getEditClusterDialog,
    onDeleteCluster: getDeleteClusterDialog,

    getLogsLink: getLogsLink,
    getMonitoringLink: getMonitoringLinkExtended,
    getMonitoringClusterLink: getMonitoringClusterLinkExtended,
});

root.render(
    <App
        store={store}
        history={history}
    />,
);
```
