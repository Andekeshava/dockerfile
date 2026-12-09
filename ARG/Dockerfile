ARG version
FROM almalinux:${version:-9}
ARG topic="docker" \
    sub_topic="ARG" \
    name="keshava"
ENV topic=${topic}
RUN echo "Topic is: ${topic}, sub_topic is: ${sub_topic}, name:${name}, version is: ${version}"
CMD ["sleep", "infinity"]