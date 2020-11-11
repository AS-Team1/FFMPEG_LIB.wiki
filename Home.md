Welcome to the FFMPEG_LIB wiki!

H265 encoder based on FFmpeg
tags: ffmpeg  H265  Video encoder  Elecard HEVC Analyzer


The H265 encoder still uses a hybrid encoding method of transformation and prediction. The input frame is processed by the encoder in units of macroblocks. First,
it is processed according to the intra-frame or inter-frame predictive coding method; then,
 the predicted value is subtracted from the current block, 
 and the residual block obtained after the subtraction is transformed and 
 quantized to generate A group of quantized transform coefficients; finally,
 this group of quantized transform coefficients are entropy encoded, together with some header information required for decoding 
 (such as prediction mode quantization parameters, motion vectors, etc.) to form a compressed code stream. 
 NAL (Network Adaptive Layer) is used for transmission and storage. In order to provide a reference image for further prediction, 
 the encoder must have a reconstruction function. In order to remove the noise generated in the codec loop and improve the image quality of the reference frame, 
 thereby improving the image compression performance, a loop filter is set, and the filtered output is the reconstructed image, which can be used as the reference image.

The main functions of the H265 codec process:
Inter and intra prediction(Estimation): After the image undergoes intra prediction and inter prediction, it is subtracted from the original video frame to form a prediction residual.
Transform and inverse transform: Transform the time-domain signal of the image into a frequency-domain signal. In the frequency domain, the energy of the signal
is concentrated in the low-frequency region, and its code rate is greatly reduced relative to the spatial signal.
Quantization and inverse quantization: Without reducing the visual effect, retain the details of the image, determine the quantization parameter (QP), 
and reduce the encoding length of the image.
Loop Filter: Filter the pixels at the block boundary to smooth the abrupt change of pixel value, eliminate the block effect in the video image, and at the same time achieve the effect of reducing noise.
Entropy Coding: Lossless coding method for data compression using statistical redundancy of information.

Flow chart of FFmpeg encoding
The following figure is a flow chart of H265 video encoder based on FFMPEG. The encoder implements the YUV420P pixel data encoding into H265 (H264, MPEG2, VP8) compressed encoded data.
First use the function avcodec_find_encoder() to find the encoder; then use the function avcodec_alloc_context() to apply for the CODEC, and the function avcodec_alloc_frame() to 
apply for the image frame space in the encoder; set the encoder parameters, including width, height, etc.; avcodec_open() to open the encoder CODEC ; Get image data; 
encode the current image avcodec_encode_video(); write the code stream file; after encoding, destroy various resources, close the encoder avcodec_close(), etc.

(1) av_register_all(): Register the H265 encoder of FFmpeg. Called avcodec_register_all(), avcodec_register_all() registered H265 encoder related components: hardware accelerator, 
encoder, Parser, Bitstream Filter, etc.;
(2) avformat_alloc_output_context2(): Initialize the AVFormatContext of the output code stream to obtain the encoding format of the output file;
(3) avio_open(): Open the output file and call 2 functions: ffurl_open() and ffio_fdopen(). Among them, ffurl_open() is used to initialize URLContext, and ffio_fdopen()
 is used to initialize AVIOContext according to URLContext. The URLProtocol included in the URLContext completes the specific protocol reading and writing. 
 AVIOContext adds a layer of "wrapping" to the read and write functions of URLContext;
(4) av_new_stream(): Create the AVStream structure of the output stream, and set the parameters and format required for encoding the output file;
(5) avcodec_find_encoder(): Find the H265 encoder by codec_id
The AVCodec structure ff_hevc_decoder corresponding to the HEVC decoder:
AVCodec ff_hevc_decoder = {
    .name                  = "hevc",
    .long_name             = NULL_IF_CONFIG_SMALL("HEVC (High Efficiency Video Coding)"),
    .type                  = AVMEDIA_TYPE_VIDEO,
    .id                    = AV_CODEC_ID_HEVC,
    .priv_data_size        = sizeof(HEVCContext),
    .priv_class            = &hevc_decoder_class,
    .init                  = hevc_decode_init,
    .close                 = hevc_decode_free,
    .decode                = hevc_decode_frame,
    .flush                 = hevc_decode_flush,
    .update_thread_context = hevc_update_thread_context,
    .init_thread_copy      = hevc_init_thread_copy,
    .capabilities          = AV_CODEC_CAP_DR1 | AV_CODEC_CAP_DELAY |
                             AV_CODEC_CAP_SLICE_THREADS | AV_CODEC_CAP_FRAME_THREADS,
    .caps_internal         = FF_CODEC_CAP_INIT_THREADSAFE | FF_CODEC_CAP_EXPORTS_CROPPING,
    .profiles              = NULL_IF_CONFIG_SMALL(ff_hevc_profiles),
    .hw_configs            = (const AVCodecHWConfigInternal*[]) {
#if CONFIG_HEVC_DXVA2_HWACCEL
                               HWACCEL_DXVA2(hevc),
#endif
#if CONFIG_HEVC_D3D11VA_HWACCEL
                               HWACCEL_D3D11VA(hevc),
#endif
#if CONFIG_HEVC_D3D11VA2_HWACCEL
                               HWACCEL_D3D11VA2(hevc),
#endif
#if CONFIG_HEVC_NVDEC_HWACCEL
                               HWACCEL_NVDEC(hevc),
#endif
#if CONFIG_HEVC_VAAPI_HWACCEL
                               HWACCEL_VAAPI(hevc),
#endif
#if CONFIG_HEVC_VDPAU_HWACCEL
                               HWACCEL_VDPAU(hevc),
#endif
#if CONFIG_HEVC_VIDEOTOOLBOX_HWACCEL
                               HWACCEL_VIDEOTOOLBOX(hevc),
#endif
                               NULL
(6) avcodec_open2(): Open the encoder. Call AVCodec's libx265_encode_init() to initialize the H265 decoder avcodec_open2() function;
avcodec_open2() -> libx265_encode_init() -> x265_param_alloc(), x265_param_default_preset(), x265_encoder_open()
(7) avformat_write_header(): write the header of the encoded H265 code stream;
(8) avcodec_encode_video2(): encode a frame of video. Encode AVFrame (to store YUV pixel data) into AVPacket (to store stream data in H265 format). 
Call the libx265_encode_frame() function of the H265 encoder;
avcodec_encode_video2() -> libx265_encode_frame() -> x265_encoder_encode()
(9) av_write_frame(): write the encoded video stream to a file;
(10) flush_encoder(): This function is called after the input pixel data is read and used to output the remaining AVPacket in the encoder;
(11) av_write_trailer(): write the end of the file of the encoded H265 code stream;
(12) close(): release AVFrame and picture buf, close H265 encoder, call libCode265_encode_close() function of AVCodec
avcodec_close() -> libx265_encode_close() -> x265_param_free(), x265_encoder_close()
