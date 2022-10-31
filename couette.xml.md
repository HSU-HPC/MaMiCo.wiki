In the following the meaning behind the settings as found in the 'couette.xml' will be explained.

### domain

* channelheight
  The distance along the z-axis of the two parallel walls enclosing the domain. The domain is defined as 
  being cubic, thus also the total domain size is dictated by this value. 
* wall-init-velocity
  The initial velocity of the wall, stored in a 3-dimensional double-valued vector. Note that it will 
  only be used when `wall-init-cycles` is unequal to zero.