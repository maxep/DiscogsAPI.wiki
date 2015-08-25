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
    [DiscogsAPI.client.user getProfile:@"rodneyfool" success:^(DGProfile *profile) {
        NSLog(@"Profile: %@", profile);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```

###### Edit Profile

```objective-c
    DGProfile *profile = [DGProfile profile];
    profile.userName    = @"vreon";
    profile.name        = @"Nicolas Cage";
    profile.homePage    = @"www.discogs.com";
    profile.location    = @"Portland";
    profile.profile     = @"I am a Discogs user!";

    [DiscogsAPI.client.user postProfile:profile success:^(DGProfile *profile) {
        NSLog(@"Profile: %@", profile);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```

#### Collection
###### Get Collection Folders

```objective-c
    [DiscogsAPI.client.user.collection getCollectionFolders:@"rodneyfool" success:^(DGCollectionFolders *collection) {
        NSLog(@"Folders: %@", collection.folders);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```
###### Get Folder

```objective-c
    DGCollectionFolderRequest *request = [DGCollectionFolderRequest request];
    request.userName = @"rodneyfool";
    request.folderID = @3;

    [DiscogsAPI.client.user.collection getCollectionFolder:request success:^(DGCollectionFolder *folder) {
        NSLog(@"Folder: %@", folder);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```
###### Get Collection Releases

```objective-c
    DGCollectionReleasesRequest *request = [DGCollectionReleasesRequest request];
    request.userName    = @"rodneyfool";
    request.folderID    = @3
    request.sort        = DGSortKeyArtist;
    request.sortOrder   = DGSortOrderAsc;
    request.pagination.page     = @3;
    request.pagination.perPage  = @25;
    
    [DiscogsAPI.client.user.collection getCollectionReleases:request success:^(DGCollectionReleasesResponse *folder) {
        NSLog(@"Releases: %@", folder.releases);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```

#### Wantlist

###### Get Wantlist

```objective-c
    DGWantlistRequest *request = [DGWantlistRequest request];
    request.userName = @"rodneyfool";
    request.pagination.page     = @3;
    request.pagination.perPage  = @25;
    
    [DiscogsAPI.client.user.wantlist getWantlist:request success:^(DGWantlistResponse *response) {
        NSLog(@"Releases: %@", response.releases);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```

###### Add Release To Wantlist

```objective-c
    DGWantRequest *request = [DGWantRequest request];
    request.releaseID   = @1;
    request.userName    = @"rodneyfool";
    
    [DiscogsAPI.client.user.wantlist addToWantlist:request success:^(DGWant *want) {
        NSLog(@"Want: %@", want);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```

###### Edit Release In Wantlist

```objective-c
    DGWantRequest *request = [DGWantRequest request];
    request.releaseID   = @1;
    request.userName    = @"rodneyfool";
    request.notes       = @"Test";
        
    [DiscogsAPI.client.user.wantlist editReleaseInWantlist:request success:^(DGWant *want) {
        NSLog(@"Want: %@", want);  
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];

```

###### Delete Release From Wantlist

```objective-c
    DGWantRequest *request = [DGWantRequest request];
    request.releaseID   = @1;
    request.userName    = @"rodneyfool";
        
    [DiscogsAPI.client.user.wantlist deleteReleaseFromWantlist:request success:^() {
        NSLog(@"Success");
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```