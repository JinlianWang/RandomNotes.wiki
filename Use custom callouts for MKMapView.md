##### 1. Add annotations to the map view, like: 
```
[self.mapView addAnnotations:
(**an array of annotation objects that implement MKAnnotation protocol**)];
```

##### 2. In the delegate of map view, implement this method to return the AnnotationView, aka, PinView. Please note the pinView.canShowCallout is set to NO, so that it will not show the default callout. 
```
-(MKAnnotationView *)mapView:(MKMapView *)mapView viewForAnnotation:(id<MKAnnotation>)annotation
{
    if ([annotation isKindOfClass:[MKUserLocation class]])
        return nil;
    
    /*Sunny: Based on the annotation object that implements MKAnnotation protocol, retrieve the necessary information to decide what custom MKAnnotationView to use for the annotation, including the default MKPinAnnotationView*/

    MKPinAnnotationView* pinView = [[[MKPinAnnotationView alloc] initWithAnnotation:annotation reuseIdentifier:AnnotationViewReuseIdentifier] autorelease];
    pinView.canShowCallout=NO;

    //more customizations to the annotation view

    return pinView;
}
```

##### 3. Implement this method in the same map view delegate to return the custom callout, a custom popover. Note that the callout direction and size can be customized as well as in related code below. 

```
-(void)mapView:(MKMapView *)mapView didSelectAnnotationView:(MKAnnotationView *)view{
    if (![view.annotation isKindOfClass:[MKUserLocation class]]){
        [self.mapView deselectAnnotation:view.annotation animated:YES];
        
/*Sunny: Create the callout popover and present it. The Content Controller shall be able to retrieve information from the annotation that is associated with the MKAnnotationView through the .annotation property.*/
       UIPopoverController *callOutPopover = [[UIPopoverController alloc] initWithContentViewController:(**call out content controller**)];
        
        [callOutPopover presentPopoverFromRect:view.bounds inView:view permittedArrowDirections:UIPopoverArrowDirectionAny animated:YES];

    }
}
```