# CORS Settings

### In permission tab:

`<CORSConfiguration>

 <CORSRule>

   <AllowedOrigin>https://vmscope.herokuapp.com</AllowedOrigin>

   <AllowedMethod>GET</AllowedMethod>

   <AllowedHeader>*</AllowedHeader>

  <MaxAgeSeconds>3000</MaxAgeSeconds>

  <ExposeHeader>x-amz-server-side-encryption</ExposeHeader>

  <ExposeHeader>x-amz-request-id</ExposeHeader>

  <ExposeHeader>x-amz-id-2</ExposeHeader>
 </CORSRule>

</CORSConfiguration>`
