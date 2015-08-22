### Images

```objective-c
    [DiscogsAPI.client.resource getImage:@"Image URL" success:^(UIImage *image) {
        //
    } failure:^(NSError *error) {
        NSLog(@"Error: %@", error);
    }];
```