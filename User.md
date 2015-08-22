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

#### Collection
###### Get Collection Folders

```objective-c
    [DiscogsAPI.client.user getCollectionFolders:@"rodneyfool" success:^(DGCollectionFolders *collection) {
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

    [DiscogsAPI.client.user getCollectionFolder:request success:^(DGCollectionFolder *folder) {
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
    
    [DiscogsAPI.client.user getCollectionReleases:request success:^(DGCollectionReleasesResponse *folder) {
        NSLog(@"Releases: %@", folder.releases);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```

#### Wantlist

```objective-c
    DGWantlistRequest *request = [DGWantlistRequest request];
    request.userName = @"rodneyfool";
    request.pagination.page     = @3;
    request.pagination.perPage  = @25;
    
    [DiscogsAPI.client.user getWantlist:request success:^(DGWantlistResponse *response) {
        NSLog(@"Releases: %@", response.releases);
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```