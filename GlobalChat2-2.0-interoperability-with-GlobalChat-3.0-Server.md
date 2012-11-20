Yes, it is completely 100% possible and supported.

This is because of the design of the ping sweeper garbage collector.

If a handle has never pinged, it is not considered eligible for this collection and is not sweeped.

That includes GC2 2.0 clients. This allows the server to be 100% interoperable and not lose the connection.

```ruby
  def clean_handles
    @handle_keys.each do |k, v|
      if @handle_last_pinged[v] && @handle_last_pinged[v] < Time.now - 10
        log "removed clone handle: #{v}"
        remove_user_by_handle(v)
      end
    end
  end
```

clean_handles itself is a new function in 3.0 server. The Ruby Nil check:

if @handle_last_pinged[v] &&

Will disable GlobalChat 2.0 clients from this sweep, because they have never pinged, required for the sweep.

This highlights the ability to check nil on new features in order to maintain protocol backward compatibility.