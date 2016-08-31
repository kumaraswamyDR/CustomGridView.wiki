Welcome to the CustomGridView wiki!



NOTE : WHILE CREATING CUSTOM CELL DON'T FORGET TO USE Self.contensize.frame instead of self.frame
To create custom grid view we need to add Three delegate methods in view 
UICollectionViewDataSource, UICollectionViewDelegate, UICollectionViewDelegateFlowLayout

Then create collection view as below

           CalenderCollectionViewLayout *flowLayout=[[CalenderCollectionViewLayout alloc] init];
        _collectionView=[[UICollectionView alloc]initWithFrame:self.frame collectionViewLayout:flowLayout];
        [_collectionView setDataSource:self];
        [_collectionView setDelegate:self];
        [_collectionView setBackgroundColor:[UIColor grayColor]];
        [self addSubview:_collectionView];
        [_collectionView registerClass:[CalenderViewCell class] forCellWithReuseIdentifier:@"cellIdent"];



Implement below delegate methods 👍 
-(NSInteger)numberOfSectionsInCollectionView:(UICollectionView *)collectionView
{
    return  1;
}

- (NSInteger)collectionView:(UICollectionView *)collectionView numberOfItemsInSection:(NSInteger)section
{
    return 9;
}

// The cell that is returned must be retrieved from a call to -dequeueReusableCellWithReuseIdentifier:forIndexPath:
- (UICollectionViewCell *)collectionView:(UICollectionView *)collectionView cellForItemAtIndexPath:(NSIndexPath *)indexPath
{
    CalenderViewCell *cell = (CalenderViewCell*)[collectionView dequeueReusableCellWithReuseIdentifier:@"cellIdent" forIndexPath:indexPath];
    
    if(indexPath.row <_startPosition)
    {
        cell.circleView.hidden = YES;
    }
    return cell;
}

- (CGSize)collectionView:(UICollectionView *)collectionView layout:(UICollectionViewLayout*)collectionViewLayout sizeForItemAtIndexPath:(NSIndexPath *)indexPath
{
    return CGSizeMake
}