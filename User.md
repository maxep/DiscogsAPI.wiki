### User

#### Identity

```objective-c
    [DiscogsAPI.client.user identityWithSuccess:^(DGIdentity *identity) {
        NSLog(@"Identity: %@", identity);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```

#### Profile
###### Get Profile

```objective-c
    [DiscogsAPI.client.user getProfile:self.identity.userName success:^(DGProfile *profile) {
        NSLog(@"Profile: %@", profile);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```