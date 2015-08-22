### Database

##### Release

```objective-c
    [DiscogsAPI.client.database getRelease:@249504 success:^(DGRelease *release) {
        NSLog(@"Release: %@", release);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```

##### Master Release

```objective-c
    [DiscogsAPI.client.database getMaster:@1000 success:^(DGMaster *master) {
        NSLog(@"Master: %@", master);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```
##### Master Release Versions

```objective-c
    DGMasterVersionRequest *request = [DGMasterVersionRequest request];
    request.masterID = @1000;
    request.pagination.page = @3;
    request.pagination.perPage = @25;

    [DiscogsAPI.client.database getMasterVersion:request success:^(DGMasterVersionResponse *response) {
        NSLog(@"Versions: %@", response.versions);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```

##### Search

```objective-c
    DGSearchRequest* request = [DGSearchRequest request];
    request.query = @"Cool band";
    request.type = @"artist";
    request.pagination.perPage = @25;

    [DiscogsAPI.client.database searchFor:request success:^(DGSearchResponse *response) {
        NSLog(@"Response: %@", response);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```