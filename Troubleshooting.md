## Logging and Monitoring

### Log Files
- `logs/trakbridge.log` - Main application log

### Monitoring Features
- Real-time stream status updates
- Connection health monitoring
- Error tracking and reporting
- Performance metrics
- Certificate expiration warnings

## Security Considerations

### Certificate Management
- P12 certificates are encrypted at rest
- Certificate passwords are hashed
- SSL/TLS verification configurable per server
- Certificate validation before storage

### Network Security
- Support for client certificate authentication
- Configurable SSL/TLS settings
- Connection timeout protection
- Rate limiting capabilities

### Data Protection
- Database encryption support
- Secure configuration storage
- Audit logging
- Session management

## Troubleshooting

### Common Issues

1. **Database Connection Errors**
   - Check database file permissions
   - Verify DATABASE_URL configuration
   - Run database migrations

2. **TAK Server Connection Failures**
   - Verify server address and port
   - Check certificate configuration
   - Test network connectivity
   - Review SSL settings

3. **GPS Stream Errors**
   - Validate plugin configuration
   - Check GPS source availability
   - Review authentication credentials
   - Monitor rate limits

4. **Performance Issues**
   - Adjust MAX_WORKER_THREADS
   - Optimize polling intervals
   - Monitor resource usage
   - Check database performance

5. **Handler Plugin Issues (IRC, Discord, Slack)**
   - **Webhook errors**: Verify the webhook URL is correct and has not been revoked
   - **IRC connection failures**: Check hostname, port, and SSL settings. Try setting Verify SSL to false for self-signed certificates
   - **Messages not forwarding**: Ensure at least one message rule is configured and enabled. Verify the CoT type pattern matches expected messages
   - **Duplicate messages**: The 5-second dedup window prevents most duplicates. Check if multiple rules match the same message type
   - **Geofence filtering too aggressive**: Verify the bounding box coordinates cover the expected area. Messages without coordinates pass the geofence check

6. **LiveUAMap Plugin Issues**
   - **No events appearing**: Verify the API key is correct and at least one region is selected
   - **HTTP 429 errors**: Rate limiting from the LiveUAMap API. Reduce poll frequency or event count
   - **Timeout errors**: Increase the timeout value or reduce the number of selected regions

7. **TrakBridge Identity Issues**
   - **Identity not showing in ATAK**: Verify Enable Identity is toggled on and a callsign is set
   - **Map marker missing**: Ensure a valid MGRS location is entered. Invalid MGRS falls back to roster-only mode
   - **Identity disappears after restart**: Check database connectivity. The UID suffix is persisted to the database

### Debug Mode
Enable debug mode for detailed error information:
```env
FLASK_ENV=development
LOG_LEVEL=DEBUG
```