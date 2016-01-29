#Test   
   
##Unit tests   
    

####CacheManagerTest   
#####Test_SetCache_CheckHasValue()   
Testing method SetCache(key, value, cacheitempolicy)   
Sets value in cache and assert that the value exists.   
   
#####Test_SetCache_CheckExpiration()
Testing method SetCache(key, value, cacheitempolicy)
Sets value in cache and waits until expiration has passed, 
then checks that cache not not contain this value   
   
#####Test_SetCache_CachePolicyDateTime()   
Sets a value to cache with method SetCache(key, value)   
Asserts cache contains this key/value    
   
#####Test_GetCache_EvaluateCacheValue()    
Sets an value to cache and then gets this value. Asserts setted and getted value are equal    
    
#####Test_GetCache_KeyDoesNotExist()    
Try to get a value with a key that does not exist     
    
#####Test_RemoveFromCache()    
Deletes key/value from Cache    
    
#####Test_RemoveFromCache_UsingFaltyKeyName()    
Try to delete from cache with invalid key     
    
